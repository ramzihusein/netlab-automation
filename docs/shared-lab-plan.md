# Shared VMware lab: porting the netlab network demo

Context for contributing the netlab network-automation demo to the shared solutions-architect
lab. That lab runs AAP 2.7 (not 2.6) on VMware, already has containerlab running, has no NetBox,
and Claude has no credentials/API access into it — the user runs every privileged command
themselves against the shared infra. This doc is the plan + the checklist of facts needed before
any of it can be built for real.

## Scope: network core + ITSM self-heal (updated)

The shared lab already has its own ServiceNow instance and its own Mattermost — reuse both
instead of standing up new ones. This brings ITSM back into scope, but only the self-heal slice;
everything that depends on the Linux/Windows fleet stays out.

In scope (ported):
- Containerlab topology (spines/leaves, VLANs, mgmt network) — `vars/netlab.yml` lab_* sections.
- NetBox (new VM, custom image w/ netbox-bgp), seeded from the topology.
- JT 23–26, 37 (Deploy Lab, Install NetBox, Populate NetBox, Configure Devices, Configure NetBox
  Webhook, Syslog Forwarder). JT 78 "Install Mattermost" is **dropped** — the shared lab's
  Mattermost is reused instead. JT 20 "Provision Infra" (AWS EC2) and JT 21 "Configure Lab Host"
  (installs Docker, builds NOS images from S3) are **also dropped** — the shared host already has
  podman, containerlab, and its images via a GitLab registry; nothing here should touch host-level
  setup. Only gap: Cisco IOL isn't present on the shared host yet, so sourcing that image is a
  small standalone task, not a rerun of JT 21.
- WF 28 (Start, minus the Mattermost-install node), WF 44 (Request Server VLAN), WF 49 (Check
  Drift and Remediate).
- EDA: NetBox → EDA → Configure Devices (direct event path — no AWS SQS path, no AWS here).
  Self-heal: device syslog → EDA → **NetLab - Self-Heal with Incident** → ServiceNow incident on
  the shared instance, same as today just pointed at a different SNOW host.
- ServiceNow: "NetLab - Sync Network Devices to CMDB" (NetBox → CMDB, one-way) and the
  **ITSM - Self-Heal Incident** JT, both against the shared instance's credentials.

Out of scope (explicitly excluded by the user): Linux/Windows demo server fleet (JT 53–76, WF
63/77/83/84) and anything ITSM-side that only exists to support it — "ITSM - Open/Close Change
Request," "ITSM - Open Incident for Failed Patching," and the "Linux/Windows - Patch with Change
Request" workflows. Also out: the AWS-specific power schedule.

## What needs to change in code (my side, once inputs below are known)

- `bootstrap/aap_bootstrap.py`: `main()` unconditionally calls `linux_side` and `windows_side` —
  neither should run (no server fleet). Plan is a `--network-only` flag that skips both.
- `servicenow_side()` is already environment-agnostic (reads `SN_HOST`/`SN_USERNAME`/
  `SN_PASSWORD` from env, no AWS/Linux coupling) — no code change, just new env values pointing at
  the shared lab's instance.
- `itsm_side()` needs restructuring: as written it indexes `linux[0]` unconditionally (crashes
  with no Linux fleet) and always installs its own Mattermost. Under `--network-only` it should
  build **only** the "ITSM - Self-Heal Incident" JT and "NetLab - Self-Heal with Incident"
  workflow (confirmed these have no Linux/Windows dependency — they only need `net_jts["NetLab -
  Self-Heal Device"]`), and skip the Mattermost-install JT/workflow-node, Open/Close Change
  Request, Incident-for-Failed-Patching, and the patch-with-CR workflows.
- Mattermost credential ("NetLab Mattermost," used to post self-heal status): point its `url`
  input at the shared lab's Mattermost (as AAP reaches it) and use a bot account/token issued
  there instead of generating a new admin/aap password pair — need the shared instance's team
  channel naming convention (discovery item below).
- `inventories(org_id, proj, aws_id, nb_cred)`: the "infra" inventory is sourced from AWS EC2
  (`source: ec2`) to find the lab host. There's no EC2 here — the containerlab host is an existing
  shared VM. This becomes a static inventory with one host (hostname/IP from the discovery
  checklist below). JT 20 "Provision Infra" either becomes a no-op/healthcheck or is dropped if
  the shared lab's host is provisioned by someone else.
- AWS credential (`AWS_CRED`) drops out entirely for this environment — nothing here calls AWS.
  SSH credential stays, but needs the key used to reach the shared containerlab host / new NetBox
  VM (set up by vCenter, not `aws_demo_key.pem`).
- `vars/netlab.yml` is one file today (not parameterized per environment). Plan: a new
  `vars/netlab-shared-lab.yml` alongside it (scaffolded below, AWS addressing section dropped,
  mgmt/VLAN addressing left as placeholders) — each environment's job templates point at their
  own vars file.
- NetBox install/populate playbooks should already be environment-agnostic (they target whatever
  `netbox_url`/credential the job template passes) — revisit once the new VM exists in case the
  custom-image build step assumes an AWS AMI/S3 image source (`s3://aap-netlab-images-...`).
- `playbooks/03_deploy_lab.yml` runs `containerlab deploy -t {{ lab_topology_file }} --reconfigure`
  with no explicit `--runtime`. The shared host uses podman (confirmed via `inspect`), not Docker;
  **still TODO**: add `--runtime podman` explicitly rather than relying on host-default
  auto-detection.

### Done (on branch `shared-lab`, not yet merged to `main` or pushed)

- `vars/netlab-shared-lab.yml`: new parallel vars file — mgmt subnet `172.20.21.0/24`, corrected
  `cisco_c8000v` image (reusing the shared host's existing pulled tag), per-node `ssh_port`
  (2221-2224) for the NAT'd-port reachability workaround below.
- `playbooks/templates/topology.clab.yml.j2`: publishes `ssh_port` as a host port when set;
  verified identical rendered output for AWS nodes (no `ssh_port`).
- `playbooks/05_populate_netbox.yml`: new NetBox custom field `clab_ssh_port`, gated so it's only
  created (and only populated) when an active node declares `ssh_port` — AWS's NetBox untouched.
- `inventories/netbox-shared-lab.yml`: new inventory source file (parallel to `netbox.yml`, which
  stays untouched), with a `compose` block turning `clab_ssh_port` into `ansible_host`/
  `ansible_port` — `configure_network.yml` and the rest need no changes, since they already get
  connection details from inventory.
- `bootstrap/aap_bootstrap.py`: `inventories()` takes an optional `devices_source_path`, default
  unchanged (AWS's path) — ready for the still-unbuilt `--network-only` bootstrap path to pass
  `inventories/netbox-shared-lab.yml` instead.

**Reachability model now resolved**: the shared host's mgmt bridge isn't routed from outside
(confirmed — see Containerlab host checklist below). Each netlab device publishes its own SSH
port instead; NetBox/AAP address devices via `containerlab.shadowman.dev:<port>` rather than a
direct mgmt IP.
- **Dependency found**: `03_deploy_lab.yml` includes `tasks/lab_state.yml`, which `slurp`s
  `{{ lab_state_file }}` (`/opt/netlab/images.json`) to map each node's `os` to a `kind` —  that
  file is **only ever written by JT 21 "Configure Lab Host,"** which we're dropping. Since the
  right values are now static and known (no dynamic image-building needed on this host), fix is a
  one-time manual step instead of new code — before the first "Deploy Lab" run, create the file
  by hand on the containerlab host:
  ```bash
  sudo mkdir -p /opt/netlab
  echo '{"eos_kind": "arista_ceos", "ios_kind": "cisco_c8000v"}' | sudo tee /opt/netlab/images.json
  ```
  (Only `eos_kind`/`ios_kind` are actually read by the template; `ceos_source`/`iol_source`/
  `c8000v_source`/`kvm` are written by JT 21 but unused downstream.)

## Discovery checklist — facts I need before building this for real

Containerlab host (shared):
- [x] Hostname: `containerlab.shadowman.dev`. User has SSH access and VMware settings access
      (vCenter) for this host, and will run playbooks against it directly.
- [x] Mgmt subnet: an existing lab "spineleaf" (podman-backed containerlab, 4 nodes: cEOS,
      c8000v x1, n9kv x2) is already running on `172.20.20.0/24` — a direct collision with
      netlab's default. Likely just containerlab's auto-assigned default (no explicit `mgmt:`
      block convention to respect), but reusing the same CIDR across labs on one host is risky
      regardless. **Decision: netlab's mgmt subnet moves to `172.20.21.0/24`**, gateway
      `172.20.21.1`, same host-ID pattern (`.11`/`.12`/`.21`/`.22` devices, `.101`/`.102` hosts).
      VLAN IDs (10/20/30/40) are internal to each lab's isolated container network namespace, not
      shared across labs on the host — no cross-lab collision risk there, only the mgmt subnet.
      Open item, not blocking: "spineleaf" is a basic topology the user expects this demo to
      eventually supersede — decommissioning it is a later decision, not part of this migration.
- [x] Images: the host already has `localhost/ceosimage:4.36.2F` (arista_ceos kind — different
      tag than `ceos:netlab`, but same underlying image, just retag). Other images on this host
      come from `registry.gitlab.com/redhatautomation/...`, not S3 — image sourcing there is
      already solved via GitLab, not your `s3://aap-netlab-images-863099780958` bucket. Cisco IOL
      specifically is **not** present in the current inspect output (only c8000v/n9kv) — still
      need to source that one.
- [x] containerlab version: `0.79.0` (commit `5ae50094a`, 2026-08-21). Modern enough that nothing
      here should be a version-compatibility concern; podman-vs-Docker is the only runtime
      difference that matters (see `--runtime podman` note above).
- [x] CPU/mem headroom: 16 cores, 62 GiB total / 35 GiB available (26 GiB used, 13 GiB
      buff/cache — some of that reclaimable) alongside the existing "spineleaf" lab's 4 nodes.
      Comfortable for netlab's 4 network nodes (2× cEOS, 2× c8000v) + 2 lightweight Linux test
      hosts — c8000v is the heavier kind (runs a VM via KVM, typically a few GiB each), so budget
      roughly 8-16 GiB more once both demos are running, well inside the 35 GiB available. Worth
      re-checking after deploy rather than assuming the estimate holds exactly.
- [x] Disk headroom: 45G root volume, 25G available, 21G used. Existing "spineleaf" lab's 4 nodes
      account for ~18GB (9.29GB images + 8.93GB containers via `podman system df`). Since we're
      reusing its already-pulled images (no extra image storage), netlab's 4 nodes + 2 hosts
      should mostly add container-layer overhead — by the same per-container pattern, budget
      another ~9-10GB, leaving ~14-15GB free. Workable, not abundant — worth monitoring after
      deploy rather than assuming the estimate holds.
- [x] Noted in passing, not blocking: 2 of the 4 existing "spineleaf" containers (`clabspine1`/
      `clabspine2`, `nexus10-ee` kind) show `(unhealthy)` in `podman ps`. Not netlab's problem to
      fix, but worth asking the lab's owner about — they're consuming resources regardless.
- [ ] **Open question that matters more than it looks**: every existing container shows a
      host-port NAT mapping (`0.0.0.0:2121->22/tcp`, etc.) rather than relying purely on a
      routable mgmt bridge — different from AWS, where devices are reached directly via mgmt IP
      because that bridge is routed into the VPC. Need to confirm once netlab's topology is up:
      is `172.20.21.x` (the new mgmt subnet) directly reachable from outside the host (NetBox,
      AAP, your laptop over VPN), or is a mapped host port (`containerlab.shadowman.dev:21xx`)
      the only way in? If it's the latter, NetBox primary IPs, AAP credentials, and the self-heal
      syslog path all need to address devices differently than the AWS environment does.
      Test: `ssh admin@172.20.21.11` (direct) vs `ssh admin@containerlab.shadowman.dev -p <mapped-port>`.

vCenter/ESXi (for the new NetBox VM):
- [ ] vCenter URL, a template/ISO to start from, datastore, network/port group, and whether you
      want me to write this as a `govc`/Terraform script or a step-by-step doc for you to execute.
- [ ] DNS entry or static IP plan for the new NetBox instance.

Shared AAP (2.7):
- [ ] Base URL, the Organization/Team `aap_bootstrap.py` should create objects under.
- [ ] Confirm execution environment / private registry story — AWS setup pushes a custom
      `netlab-ee` to a hub registry (`hub_push` credential); does the shared AAP have an
      equivalent, or does this need a different EE distribution method?
- [ ] Git project setup: same public repo (`ramzihusein/netlab-automation`), new branch, or a
      subdirectory — and whether the shared AAP auto-syncs projects on push or needs a manual sync.

Shared ServiceNow instance:
- [ ] Instance URL (`https://devNNNNN.service-now.com` or corporate instance).
- [ ] An API user/credential for the integration (today: a Machine identity with `itil` +
      `cmdb_inst_admin` roles) — confirm what role you can get there, since it drives whether
      CMDB sync and incident creation both work or only one does.
- [ ] Whether `change_request`/`incident` need an assignment group set on every state change like
      on the personal PDI (shared SNOW setups can differ here — worth checking rather than
      assuming).

Shared Mattermost:
- [ ] URL as AAP reaches it (internal vs. external hostname, like `chat-int` vs `chat` on AWS).
- [ ] Team/channel to post self-heal status into (today: team `netlab`, channel `netlab-ops`) —
      use existing or create a new channel.
- [ ] A bot account/token (or incoming webhook) for AAP to post as, rather than generating new
      admin/aap passwords like the from-scratch install does.

## Access notes

- `containerlab.shadowman.dev` and some other shared-lab components require being on the VPN to
  reach at all. Since I have no network access into that environment anyway (you run everything),
  this mainly means: make sure VPN is connected before running any command I hand you against
  these hosts, and double-check whether the shared AAP/NetBox/ServiceNow/Mattermost endpoints need
  it too (worth confirming per-component rather than assuming they all do or don't).

## Next step
Once you've gathered the above, I'll scaffold `vars/netlab-shared-lab.yml` with real values, add
the `--network-only` flag to `aap_bootstrap.py`, and produce the exact bootstrap command + any
vCenter provisioning script for you to run.
