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
- [x] **Resolved**: tested directly — a connect to a "spineleaf" node's mgmt IP hung, only its
      published host port worked, confirming the mgmt bridge isn't routed from outside this host
      (unlike AWS). Full fix implemented on branch `shared-lab`: per-node `ssh_port`, topology
      template publishes it, new NetBox custom field `clab_ssh_port`, new inventory source with a
      `compose` block turning it into `ansible_host`/`ansible_port`. See "Done" section above.

vCenter/ESXi (for the new NetBox VM):
- [x] vCenter URL: `vcenter.shadowman.dev` (`/Shadowman-DC` datacenter). `containerlab.shadowman.dev`
      lives at `/Shadowman-DC/vm/Lab virtual machine/`.
- [x] **Decided: build a separate new VM** (e.g. `netlab-netbox.shadowman.dev`). SSH investigation
      of `netbox.shadowman.dev` found it's not actually bare — there's a real `netbox-docker`
      reference deployment there (NetBox 4.2, Postgres 17, Redis/Valkey, worker, housekeeping),
      just every container `Exited` for 22 months (httpd's default page on 80/443 is all that's
      actually running). Chose not to touch/start it: unconfirmed ownership, and starting
      22-month-stale containers is low-risk but not zero-risk (unknown what a housekeeping job or
      webhook retry might do on wake). Building fresh keeps this fully within what's understood
      and owned, at the cost of some redundancy. Still worth telling the colleague what was found,
      just not as a blocker anymore.
- [x] Template: **`RHEL9_ShadowMan`** (confirmed a real template via `config.template=true`; 4GB
      RAM, 2 vCPU, guest OS tag matches correctly — `RHEL10_ShadowMan` also exists but its guest
      OS tag incorrectly says RHEL9, a stale label from cloning, so RHEL9 is the cleaner pick).
- [x] Datastore: **`vsanDatastore`** (74.5TB total, 63.7TB free — the real shared storage; the
      `vxrail0{1,2,3}-local` datastores are ~95GB each, likely just per-node boot/cache, not
      meant for general VMs).
- [x] Network: **`LAN02`** — matches both `containerlab.shadowman.dev` and the previous (dormant)
      `netbox.shadowman.dev` attempt, which both use it; `aap.shadowman.dev` itself is on a
      separate `Infrastructure` network (core platform vs. lab/demo VMs).
- [x] Hostname: **`netbox2.shadowman.dev`** — chose agnostic over project-branded (not
      `netlab-netbox`), and avoids the collision with the dormant `netbox.shadowman.dev`.
      Deliberately not "final" — plan is to reclaim the plain `netbox` name later once the old
      dormant VM's fate is decided, via: vSphere object rename (trivial), a guest-level
      `hostnamectl set-hostname` + any hostname references in NetBox's own config (small
      follow-up, not automatic), and a DNS record repoint.
- [x] Confirmed `netbox2.shadowman.dev` is free. Took some digging: `dig` returned the same IP
      (`209.235.187.165`) for this name, a known-real host, AND a deliberately made-up name —
      turned out `dig` was hitting public DNS, which has a wildcard/catch-all for the publicly
      registered `shadowman.dev` domain, unrelated to the internal zone. `ping` uses the correct
      VPN-aware resolver (verified: `ping containerlab.shadowman.dev` correctly resolved to its
      real internal IP `172.16.2.130` and got a reply) — its "cannot resolve" for `netbox2` is the
      trustworthy, genuine answer.
- [x] **Done.** VM provisioned: cloned from `RHEL9_ShadowMan` (vsanDatastore, LAN02, folder
      `/Shadowman-DC/vm/Lab virtual machine/`), DHCP-assigned `172.16.2.159`. Tagged to match
      `containerlab.shadowman.dev`'s convention (`ansible_managed`/`ramzi@shadowman.dev`/`RHEL`/
      `prod`) so the `VMWare Production` dynamic inventory source would actually pick it up (its
      filter requires the `ansible_managed` tag — initially missing, which is why it wasn't
      appearing after sync). Ran job template **"Initial Config Multi"** (id=451, the shared
      lab's standard "join IdM/Satellite/etc." utility) against it — joined to IdM, SSH via IdM
      credentials confirmed working, and DNS (`netbox2.shadowman.dev` → `172.16.2.159`) appears
      auto-registered as a side effect of IdM enrollment, no manual DNS step needed. (Turned out
      to be a stale local macOS DNS cache, not real propagation delay — fixed with
      `dscacheutil -flushcache; killall -HUP mDNSResponder`.)
- [x] Noted in passing: other VMs in this vCenter suggest the shared AAP's own components —
      `aapcontroller1`/`aapcontroller2`/`aapdb`/`aapeda`/`aapreport`, plus `aappah.shadowman.dev`
      (likely a Private Automation Hub — relevant to the EE/registry question below). A separate
      `tower1`/`tower2`/`towerdb`/`towereda`/`towerpah` set also exists — unclear if that's a
      second/legacy AAP deployment or something else; worth asking about if it becomes relevant.

Shared AAP (2.7):
- [x] Base URL: `aap.shadowman.dev`, confirmed AAP 2.7 (browser UI), Controller 4.8.14, EDA
      1.3.15, Hub 4.12.12 — so there's an Automation Hub, relevant to the EE/registry question
      below. (`aaplightspeed.shadowman.dev:8448` — guessed earlier from the VM naming pattern —
      was wrong; that's where the now-dead claude.ai MCP connector lived, unrelated to AAP itself.)
- [x] Org: **Networking** (id=2) — established convention here: holds both shared "SSP
      Networking/F5/Citrix" projects and individual SAs' personal projects (dgreen, ccalderon,
      LJ). User already has a project there (`vxlan demo`, `github.com/ramzihusein/vxlandemo.git`)
      — same shape fits netlab. Team: likely **Network Ops** (id=14, already exists in this org,
      matching the name `aap_bootstrap.py`'s `rbac()` already expects) — reuse rather than create
      a new team, pending confirmation it's the right one to use (not necessarily "owned" by the
      user).
- [x] EE/registry: confirmed real — Automation Hub is active, other SAs push custom EEs there as
      `aap.shadowman.dev/<topic>ee:<timestamp>`. Initially hit a wall pulling the existing
      "Automation Hub Shadowman Network EE" (`networkee`) image to inspect it — raw registry pulls
      kept truncating at ~96MB (server-side cap). **Fixed by using Docker Desktop instead of
      podman** (podman is a dead end on this Intel Mac — Homebrew's current formula requires
      arm64) — a full `docker pull` worked fine.
      - Collections confirmed present in `networkee`: `arista.eos`, `cisco.ios`,
        `ansible.netcommon`, `netbox.netbox` (3.24.0, satisfies netlab's `>=3.19.0`), plus
        `pynetbox` (7.9.0, the Python package netbox.netbox modules need). `ansible.posix` is
        missing, but only used by Linux-fleet playbooks that are out of scope here anyway.
      - **Gap found, then resolved**: `servicenow.itsm` is not in `networkee`, and
        `servicenow_sync_network.yml`/`itsm_self_heal_incident.yml` (both in scope) need it
        directly. Initially assumed this meant building netlab's own EE — wrong assumption: AAP
        job templates each set their own `execution_environment` independently (confirmed —
        `aap_bootstrap.py`'s `job_templates()` already does this on AWS, passing both a base
        `ee_id` and `netlab_ee_id` for different JTs). Checked the Hub's own
        `ee-supported-rhel9:latest`: it has `servicenow.itsm` (2.16.0) built in, and neither ITSM
        playbook touches `netbox.netbox`/network modules directly (NetBox data comes through the
        dynamic inventory, a separate concern) — so the base EE alone covers them.
      - **Final EE decision, no new build needed**: network JTs (Configure Devices, Deploy Lab
        checks, VLAN workflow, drift/remediate) use existing **"Automation Hub Shadowman Network
        EE"**; ITSM JTs (Sync Network Devices to CMDB, Self-Heal Incident) use existing **"Hub
        Default execution environment"**. Both already exist on this AAP — nothing to push.
- [x] Git project setup: new Project in the Networking org, pointing at
      `github.com/ramzihusein/netlab-automation`, branch `shared-lab` — matches the existing
      personal-project convention in this org.
- [x] Sync mode: **manual trigger, not auto-sync on push**. Decision: the project won't change
      often, and multiple people unfamiliar with it will run demos — auto-sync risks a demo
      breaking mid-run from an unrelated push landing at the wrong moment. Matches the existing
      AWS convention of treating project sync as a deliberate step (`CLAUDE.local.md`: "after
      pushing playbook changes, force a project sync — the 60s cache can run stale code").

Shared ServiceNow instance:
- [x] Instance URL: `ven07619.service-now.com` (note the `ven` prefix, unlike the personal PDI's
      `dev` prefix — a different instance class, not a typo).
- [x] **No new credential needed.** Existing credential "ServiceNow ITSM Credential" (id=70,
      type "ServiceNow ITSM Credential", org Infrastructure) already points at
      `https://ven07619.service-now.com/`, username `ansible` — exactly matches. Confirmed
      already reused cross-org (Networking-org JTs `dgreen-close-change-request` etc. already
      attach it), so netlab's ITSM JTs can do the same. Its actual role/permissions aren't
      directly visible via the API, but it's used broadly across ~60 existing JTs for CMDB and
      change-request operations — reasonable to infer it already covers what netlab needs.
- [ ] Whether `change_request`/`incident` need an assignment group set on every state change like
      on the personal PDI — still worth a quick check against this instance specifically once
      netlab's ITSM JTs are built, since this is playbook-level behavior, not credential config.

Shared Mattermost:
- [x] URL: `https://cicd.shadowman.dev:8065`, team `ansible` (not `netlab` like AWS). Internal
      reachability already confirmed fine (components reach each other without VPN).
- [x] **No new bot token needed.** Existing credential type "Mattermost API Key" (id=136,
      "Mattermost Shadowman", org Infrastructure) is already reused cross-org (e.g. the `Cloud`
      org's "Send to AI-Display AI Response" JT uses it, with `extra_vars: mattermost_url:
      https://cicd.shadowman.dev:8065` — matches exactly) — netlab can attach the same credential.
- [x] Channel created: **Network Ops** (team `ansible`, `cicd.shadowman.dev`) — nicely matches
      the AAP "Network Ops" team name too, consistent naming across both.

## Access notes

- [x] VPN model clarified: it's for *external/user* access to components without public
      addresses — all components reach each other internally without VPN regardless. Resolves
      the open question about whether AAP's execution environment can reach Mattermost (it can —
      internal path, no VPN involved) and means the new NetBox VM will be reachable by AAP the
      same way once deployed, wherever it lands on that internal network.
  - `containerlab.shadowman.dev` itself still needs VPN for *you* to reach it directly (SSH,
    vCenter work) — that's unchanged, just a "your laptop" concern, not a component-to-component
    one.
  - Doesn't change the mgmt-bridge finding above: that's a separate, host-local podman network
    that isn't part of the routed internal network at all (not even for AAP) — the NAT'd
    `ssh_port` workaround stays necessary regardless of this VPN clarification.

## Progress: NetBox installed

`netbox2.shadowman.dev` is up and verified — NetBox 4.3.7, `netbox_bgp` 0.16.1 plugin loaded,
`aap` API token confirmed working from outside the VM (`/api/status/`, `/api/plugins/bgp/session/`
both 200). Installed via a dedicated "Install Netbox" JT on the shared AAP (Networking org),
using a small static inventory (`role_netbox` group, just this host) and the existing
`Shadowman Local Root` SSH credential + a new `NetBox API` credential type/instance (mirroring
AWS's exactly, per `bootstrap/aap_bootstrap.py`'s `credential_types()`).

Needed one real fix along the way: `04_install_netbox.yml`'s Docker-install step only had an
Ubuntu/apt path (this host is RHEL 9) — fixed with `tasks/docker_rhel.yml` + a conditional
include, committed and pushed to `shared-lab`.

Known, accepted gap: the playbook's second play (verifies AAP can reach NetBox) targets
`hosts: localhost`, which never matches when the JT's `limit` is set to `role_netbox` — it
silently skips. Not a real problem (we verified the same things manually, same result), but
worth knowing if this JT's success/failure status alone is ever trusted without checking stdout.

## Progress: NetBox populated, topology deployed

**Populate NetBox**: succeeded (after a few real bugs found by actually running it — see below).
Site slug for this environment: **`shadowman`** (not `netlab-*`, same "agnostic over
project-branded" preference as `netbox2`'s naming). Device reachability verification was
deliberately skipped on that run (expected — devices didn't exist yet), confirmed by hand later.

**Deploy Lab**: fully successful, including the device-reachability play — this was the first
live end-to-end test of the whole `ssh_port`/NAT'd-port workaround (topology template, NetBox
custom field, inventory compose, and now this playbook's reachability check), and it worked:

```
eos-spine1 -> 172.20.21.11   ios-spine2 -> 172.20.21.12
eos-leaf1  -> 172.20.21.21   ios-leaf2  -> 172.20.21.22
```

All reached via `lab_external_host:ssh_port` (not AWS's direct-`mgmt_ip` path), as designed.
Confirmed non-colliding with the host's existing "spineleaf" lab throughout (separate container
names, bridge, subnet, and NAT'd ports — see below).

Bugs found and fixed by actually running `05_populate_netbox.yml` and `03_deploy_lab.yml` for
real (none of these were caught by just reading the code, consistent with this whole exercise's
"check before running" habit not catching everything — some things only new, never-before-run
code actually surfaces):
- `vars_files` hardcoded to AWS's `vars/netlab.yml` in both playbooks (`netlab_vars_file` override)
- `aws_prefixes`, `server_ip_range`, `aws_region`, hardcoded `site_slug`/Site name - all AWS-only,
  now guarded/overridable (`netlab_site_slug`, `netlab_site_name`, `netlab_site_description`)
- A `when: server_ip_range is defined and server_range.json.count == 0` compound condition didn't
  short-circuit the way Python/Jinja normally would - fixed with a `block` instead
- A duplicate YAML `when:` key from a bad edit (silently used the wrong condition - the second
  one YAML keeps) - caught once, fixed, validated with `yaml.safe_load` from then on
- NetBox 4.3 renamed custom fields' `content_types` to `object_types` - first real test of the
  `clab_ssh_port` custom field against a live NetBox surfaced this
- `03_deploy_lab.yml`'s `containerlab deploy`/`inspect` had no `--runtime` flag (AWS uses Docker,
  this host uses podman - `netlab_container_runtime`, now set in the shared-lab vars file) and
  its reachability check hit `item.mgmt_ip` directly, missing the NAT'd-port treatment every
  other piece of this already had (`lab_external_host`, same vars file)

## Progress: Configure Devices working

New JT "Configure Containerlab from Netbox" (`playbooks/configure_network.yml`) — needed no code
changes at all (it's purely NetBox-driven, no AWS-specific vars_files like the other two
playbooks had). New pieces built for it:
- A dynamic NetBox-sourced inventory ("Netbox Devices"), SCM-type pointing at
  `inventories/netbox-shared-lab.yml` (had to type the path manually — the AAP UI's file-browser
  dropdown for inventory sources didn't pick up the file, even after a Project sync; a plain text
  path field worked fine). Confirmed its `compose` block works correctly on a real sync:
  `eos-leaf1`'s `ansible_host`/`ansible_port` came back as `containerlab.shadowman.dev`/`2223`,
  exactly as designed.
- A new device-login credential (`admin`/`admin`, matching AWS's "NetLab Devices" equivalent —
  nothing to reuse here, lab-specific).

First run found a real data gap, not a code bug: `ntp_servers`/`name_servers` were left as empty
TODO placeholders when `vars/netlab-shared-lab.yml` was first scaffolded, and
`eos_ntp_global`/`ios_ntp_global` reject an empty list with `state: replaced`. Filled in with
public values (`pool.ntp.org`, `1.1.1.1`/`8.8.8.8`) per the user's choice. Caught a second gotcha
fixing it: `configure_network.yml` reads config context as a host variable cached at **inventory
sync time**, not fetched live — editing the config context in NetBox's UI needed a fresh
inventory sync before the next JT run would see the new values, not just a playbook rerun.

## Progress: EDA event path working end-to-end

NetBox change → EDA → AAP job launch confirmed live: editing a device's description in NetBox's
UI (as a real user, not `aap`) triggered job 146466 with
`extra_vars: {"changed_device": "eos-leaf1", ...}` and the full `ansible_eda` event context
attached — exactly as designed. Built:

- **EDA project** "Netbox Rulebooks" (org Networking) pointing at this repo, branch `shared-lab`.
  **Gotcha**: it was created with `scm_branch` left blank, silently defaulting to `main` and
  pinning to the exact commit `main` was at before this whole session started — syncing it
  endlessly would never have picked up any of our work. Had to explicitly set the branch field.
- **EDA credential** "NetLab NetBox Webhook" (Token Event Stream type) — a token we generated,
  which NetBox sends back as its webhook's `Authorization` header.
- **Reused** the existing "Ansible Automation Platform" EDA credential (id=28, service account
  `eda`) rather than creating a new one — confirmed already shared/reused across 30+ activations
  from many different people, same cross-org-reuse pattern as the ServiceNow/Mattermost
  credentials found earlier.
- **Event stream** "Netbox Webhook", using that credential.
- **`rulebooks/netbox_events.yml` parametrized**: every `run_job_template` action hardcoded
  `organization: Default` / `name: NetLab - Configure Devices` — this file is shared with AWS's
  own existing EDA activation, so hardcoding shared-lab's values directly would silently break
  anything that merges this branch back to `main` later (not an immediate break today, since the
  two environments' EDA projects point at different branches — but unsafe for the eventual
  merge). Added `netlab_jt_name`/`netlab_jt_org` with AWS-preserving defaults, set as this
  activation's own extra vars.
- **Activation** "NetLab NetBox Changes", mapped to the event stream, using the reused AAP
  credential. Needed recreating (not just restarting) after the rulebook fix — event-stream
  activations carry the rulebook hash in their source mapping, which a plain restart didn't
  refresh but a full recreate did.
- **In NetBox directly**: a webhook ("NetLab events") pointing at the event stream's URL with
  the generated token as its `Authorization` header, plus an Event Rule binding it to
  device/interface/IP/VLAN/ASN/BGP-session/config-context changes — created by hand rather than
  via `07_configure_netbox_webhook.yml` (that playbook's only real value is AWS's direct/aws
  path-switching logic, which doesn't apply here; still fixed its `vars_files` hardcoding anyway
  since it's a one-line change).
- **RBAC gap found**: the shared `eda` service account has zero team memberships — every job
  template it can launch elsewhere was granted access individually, object by object, not via
  any team. Had to explicitly grant it Execute on "Configure Containerlab from Netbox" before the
  activation could launch it (surfaced as a misleading "job template ... does not exist" error,
  not a permissions error — AAP doesn't reveal objects a user can't see).
- `ntp_servers`/`name_servers` fix (NTP config push) exposed a device field change along the way:
  NetBox's Site description now shows `"containerlab on EC2 ()"` with an empty region — cosmetic
  only, from `aws_region`'s `default('')` fallback; worth a `netlab_site_description` override
  later if it's ever worth tidying, not urgent.

## Progress: Splunk-driven remediation working end-to-end

Device logs now go to the shared lab's Splunk, and an interface shut or a hand-made config change
on any of the four devices is fixed automatically. Tested on both vendors (ios-spine2 Gi3,
eos-leaf1 Ethernet3): the interfaces job restores the port within about 10-15 s, the full
NetBox reconcile follows 60 s later, and nothing runs after that (no loop). This replaces the
legacy "Splunk" interface-down demo; its owner changed the legacy rulebook to ignore our devices.

The earlier blocker (devices couldn't reach Splunk at `172.16.2.101`) is gone: we use the shared
lab's existing Splunk inputs, `5516` (Arista, `index=arista`, sourcetype `arista_switch_log`) and
`5515` (IOS over TCP, `index=cisco`, sourcetype `cisco:ios`), set in `vars/netlab-shared-lab.yml`
as `splunk_syslog`. Built:

- **Device logging** (`base_services` role), shared lab only (`splunk_syslog` defined):
  - IOS sends no hostname by default, so Splunk showed `host=Dec` or the message tag. Fixed with
    `logging origin-id string <name>.netlab.shadowman.dev`. It must live in `ios_syslog.yml.j2`:
    `ios_logging_global` with `state: replaced` owns every `logging` line and deleted it seconds
    after `ios_config` set it.
  - IOS stamped syslog in UTC with no zone, and Splunk filed the events 5 h in the future, so a
    real-time alert never saw them. Fixed with `clock timezone`/`summer-time` plus
    `service timestamps log datetime msec localtime show-timezone`, as the lab's other IOS
    devices do.
  - NTP is set by IP (`ntp_servers`, time.google.com): hostname lookups in the IOS mgmt VRF
    `clab-mgmt` hang, so with `pool.ntp.org` the clock never synced.
- **Splunk alerts** "Containerlab Interface Down" and "Containerlab Config Change" (real-time,
  per-result, "Ansible Action" webhook add-on, so the payload is `event.payload.results.*`).
  Searches filter on `host=*.netlab.shadowman.dev`. Real-time per-result alerts can't use
  `stats` or other transforming commands. The add-on's target is global, so every alert posts to
  the shared "Splunk" event stream.
- **Reused the shared "Splunk" event stream** (id 10, Infrastructure org) on purpose, for the
  customer story "one event stream, several rulebooks from different teams". Each rulebook must
  therefore filter for its own hosts.
- **`rulebooks/splunk_containerlab.yml`**, activation "Splunk Containerlab Remediation"
  (restart policy Always; on-failure doesn't restart after a rule error):
  - interface down → JT 1601 "Configure Containerlab Interfaces from Netbox"
    (`configure_interfaces.yml`), limit the device, throttled `once_within: 60 seconds`;
  - config changed by anyone but `aap` → JT 1592 "Configure Containerlab from Netbox", after 60 s
    with no further changes (`once_after`). **Gotcha**: `once_after` hands the action `event` for
    one match but `events` for several, so the limit expression handles both.
- **Loop guard**: AAP logs in to the devices as a separate local user `aap` (credential
  "Containerlab Devices Automation"), so its own fixes log `Configured ... by aap` and are
  ignored. **Manual step**: the `aap` login was added on each device by hand and isn't created by
  any playbook, so re-create it after a topology redeploy (automating it was deferred: it would
  need a playbook run as `admin` plus a custom credential type for the password).
- RBAC again: the `eda` service account needed Execute on JT 1601, as with JT 1592.
- Event-stream activations keep the rulebook version they were created with: after changing the
  rulebook, sync "Netbox Rulebooks" and **delete and recreate** the activation.

Still open from this piece: move the Splunk host/ports from `vars/netlab-shared-lab.yml` into
NetBox's "Global services" config context; ServiceNow incident and Mattermost post around a
remediation.

## Next step

Network core, device config push, and the EDA event path are all working end-to-end now. The
`--network-only` flag in `aap_bootstrap.py` is still unbuilt — still useful eventually for a
clean, repeatable bootstrap from scratch, but everything so far has been done by hand-building
individual objects, which has also been the thing that surfaced every real bug and gotcha along
the way (none of them were visible from just reading the code). Remaining piece: the VLAN/drift
workflows (WF 44 / WF 49 equivalents). Self-heal now works through Splunk (see above); the
ServiceNow incident and Mattermost post around it are next.

## AAP device login ("aap") after redeploys (added 2026-12-18)

A redeploy of the lab (ours, or the host's maintenance) wipes the `aap` device login, and every
job using credential "Containerlab Devices Automation" then fails. JT **"Configure Containerlab
Device Login"** (`playbooks/configure_device_login.yml`) re-creates it:
- Logs in as `admin` (machine credential "Containerlab Devices Admin").
- Password from a custom credential type "Containerlab Device Login" (fields `username`,
  `password`; extra_vars `device_login_user`, `device_login_password`). Same values as
  "Containerlab Devices Automation": change both together.
- Role/privilege from NetBox config context "NetLab - Device logins" (`local_users`). The password
  is never stored in NetBox.
- Runs after Deploy Lab and on a schedule. With nothing to do it sends no config; when it adds the
  login, Splunk's "Containerlab Config Change" alert follows (change by `admin`), which re-applies
  NetBox config to that device.
