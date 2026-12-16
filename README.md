# AAP Capstone: Server Baseline Automation

Applies a standard build to a RHEL 9 server and a Windows Server 2022 server from one
Red Hat Ansible Automation Platform (AAP) 2.7 controller, then validates the result.
Runs as an AAP workflow: both baselines in parallel, each followed by its own validation.

---

## Lab environment

Five VMs on AWS EC2 (us-east-2), one VPC, all sharing one internal security group.

| VM | Private IP | Instance | Role |
|---|---|---|---|
| controller.lab.local | 172.31.45.195 | m7i-flex.xlarge (16 GB) | Platform gateway (web UI, login) + automation controller (runs jobs) + Redis |
| hub.lab.local | 172.31.40.102 | m7i-flex.xlarge (16 GB) | Private automation hub + metrics service |
| db.lab.local | 172.31.46.202 | m7i-flex.xlarge (16 GB) | PostgreSQL for every AAP component (installer-managed) |
| node1.lab.local | 172.31.10.27 | t3.small | Managed node, RHEL 9 |
| win1.lab.local | 172.31.41.81 | c7i-flex.large | Managed node, Windows Server 2022 |

- **AAP 2.7, containerized install** (Podman). 2.7 removed the RPM installer, and its
  preflight check requires 16 GB RAM on every platform VM.
- **Control plane:** controller, hub, db. **Managed nodes:** node1, win1.
- Event-Driven Ansible not installed (not needed for this project).

### Network and communication

| From → To | Port | Purpose |
|---|---|---|
| Your IP → controller | 22, 443 | SSH; AAP web UI (or SSH tunnel) |
| Your IP → win1 | 3389 | RDP |
| controller → node1 | 22 (SSH) | Linux automation, key-based, `sudo` for root |
| controller → win1 | 5986 (WinRM HTTPS, NTLM) | Windows automation, no agent installed |
| gateway → hub/metrics | 84xx (HTTPS) | Gateway routes UI/API calls to each component |
| controller, hub → db | 5432 | PostgreSQL |
| controller → node1/win1 | 80 | Validation fetches each status page |

Security group rule between lab VMs: **All TCP, source = the security group itself**.
Access from the internet is limited to your own IP.

---

## Repository layout

```
aap-capstone/
├── linux_baseline.yml        # Playbook 1: RHEL 9 baseline     (hosts: linux)
├── windows_baseline.yml      # Playbook 2: Windows baseline    (hosts: windows)
├── validate.yml              # Playbook 3: post-run checks, two plays (linux, windows)
├── site.yml                  # all three in order, for command-line use only (see note)
├── .ansible-lint-ignore      # one intentional exception (strategy: free in validate.yml)
├── vars/
│   └── secrets.yml           # ENCRYPTED with ansible-vault (lab admin password)
├── collections/
│   └── requirements.yml      # ansible.posix, ansible.windows
└── roles/
    ├── linux_baseline/
    │   ├── defaults/main.yml # variables (linux_baseline_*), override without editing tasks
    │   ├── tasks/main.yml    # packages, services, firewall, group/user, hardening, pages
    │   ├── handlers/main.yml # restart httpd only when its config changes
    │   └── templates/        # motd.j2, index.html.j2 (Jinja2)
    └── windows_baseline/
        ├── defaults/main.yml # variables (windows_baseline_*)
        ├── tasks/main.yml    # IIS (async, block/rescue), service, folder, group, admin user, registry, page
        └── templates/        # index.html.j2
```

| Playbook | Does | Demonstrates |
|---|---|---|
| linux_baseline | Installs httpd/firewalld/chrony/vim; starts + enables services; opens http in firewalld; creates `automation` group + `labadmin` user; sets `ServerTokens Prod`; deploys login banner + status page | Modules, loops, variables, facts, templates, handlers, `become` |
| windows_baseline | Installs IIS; sets W3SVC to Automatic; creates `C:\Automation`, `Automation Operators` group, `labadmin` user (password from Vault), registry values under `HKLM:\SOFTWARE\AnsibleLab` (incl. `LastRunStatus`); deploys status page | WinRM, `ansible.windows` modules, `register` + `when` (conditional reboot), **error handling with `block` / `rescue` / `always`**, **async** install, **Ansible Vault** secret, `no_log` |
| validate | Reads expected values from each role's defaults with a **`lookup`**, then asserts services, users (Linux and Windows), firewall, registry (version + `LastRunStatus`), folder; fetches each status page **from the controller** and checks the marker and version. Changes nothing. | `lookup('ansible.builtin.file')` + `from_yaml`, **`strategy: free`**, `assert`, `loop`, `uri`, `service_facts`, `delegate_to` |

### Error handling (windows_baseline)

The IIS steps sit in a `block`. If any of them fails:
- **rescue** writes `FAILED at: <step name>` to `HKLM:\SOFTWARE\AnsibleLab\LastRunStatus`, then stops
  the job with a message naming the failed step and the reason (`ansible_failed_task`, `ansible_failed_result`);
- **always** prints a "section finished" message whether the block succeeded or failed.

A fully successful run ends by setting `LastRunStatus` to `SUCCESS`, and validation checks for it.

### Lookups (validate)

Each validation play loads its role's `defaults/main.yml` with
`lookup('ansible.builtin.file', ...) | from_yaml`. Lookups run on the controller. Expected values
(version, services, user, folder, registry key) are never hard-coded, so changing a role default
automatically changes what validation checks.

### Asynchronous actions (windows_baseline)

The IIS install uses `async: 900` and `poll: 15`: it may run up to 15 minutes, and Ansible checks
on it every 15 seconds. The install runs as a background job on win1, so a long install isn't
tied to one open WinRM connection.

### Strategy (validate)

Both validation plays use `strategy: free`: each host works through its checks independently,
instead of the default `linear` strategy (all hosts finish a task before any starts the next).
Validation checks are independent per host, so no host waits on a slow one. With one host per
group the effect isn't visible yet; it matters as groups grow. `ansible-lint` warns about `free`
because `run_once` tasks behave differently under it. validate.yml has none, so the warning is
recorded as intentional in `.ansible-lint-ignore`.

### Ansible Vault (windows_baseline)

`vars/secrets.yml` holds the Windows `labadmin` password and is encrypted with `ansible-vault`.
`windows_baseline.yml` loads it with `vars_files`; AAP decrypts it at runtime with a **Vault**
credential. The task uses `no_log: true` and `update_password: on_create`, so the password never
appears in job output and reruns stay idempotent.

On the controller (vault password required for each):

```bash
ansible-vault view  vars/secrets.yml    # show the contents
ansible-vault edit  vars/secrets.yml    # change the admin password
ansible-vault rekey vars/secrets.yml    # change the vault password (then update the AAP credential)
```

### Course topics covered

| Course topic | Where |
|---|---|
| Inventory, variables, file separation | AAP Lab inventory; group vs host variables; role `defaults/` |
| Playbooks, modules | Three playbooks; `dnf`, `service`, `firewalld`, `win_feature`, `win_regedit`, ... |
| Handlers | `Restart httpd` when `httpd.conf` changes |
| Roles, collections | Two roles; `collections/requirements.yml` |
| Jinja2 templating | Status pages and MOTD from `ansible_facts` and role variables |
| Error handling | `block` / `rescue` / `always` in windows_baseline; `assert` + `fail_msg` in validate |
| Lookups | `lookup('ansible.builtin.file')` in validate |
| Asynchronous actions | `async` / `poll` on the IIS install |
| Strategy | `strategy: free` on both validation plays |
| Vault | `vars/secrets.yml` encrypted with ansible-vault, decrypted by an AAP Vault credential; `no_log` |

Quality checks: passes `ansible-playbook --syntax-check` and `ansible-lint` (production profile).
All tasks use fully qualified module names and describe end states, so reruns are idempotent.

---

## AAP configuration

### Credentials (Automation Execution → Infrastructure → Credentials)

| Name | Type | Details |
|---|---|---|
| Linux SSH | Machine | User `ec2-user`, controller's private key (`~/.ssh/id_rsa`), privilege escalation `sudo` |
| Windows WinRM | Machine | User `ansible` (local admin on win1), password |
| Capstone Vault | Vault | Vault password for `vars/secrets.yml` (Vault identifier blank) |

A template can hold one credential **per type**, so 02 can carry both *Windows WinRM* (Machine)
and *Capstone Vault* (Vault).

### Inventory: `AAP Lab`

| Group | Group variables | Host | Host variables |
|---|---|---|---|
| linux | none (SSH is the default) | node1.lab.local | `ansible_host: 172.31.10.27` |
| windows | `ansible_connection: winrm`<br>`ansible_port: 5986`<br>`ansible_winrm_transport: ntlm`<br>`ansible_winrm_server_cert_validation: ignore` | win1.lab.local | `ansible_host: 172.31.41.81` |

Shared connection settings go on the group; anything specific to one machine (its IP)
goes on the host. Host variables override group variables.

### Project

`Capstone Baseline`: Git, URL = this repo, **Update revision on launch** enabled.
The sync also installs `collections/requirements.yml`.

### Job templates

A job template can hold only **one credential of each type**, and both credentials are
type *Machine*. Validation is therefore split into two templates, using **Limit** to pick the play.

| Name | Playbook | Credential | Limit |
|---|---|---|---|
| 01 - Linux Baseline | linux_baseline.yml | Linux SSH | — |
| 02 - Windows Baseline | windows_baseline.yml | Windows WinRM **+ Capstone Vault** | — |
| 03a - Validate Linux | validate.yml | Linux SSH | `linux` |
| 03b - Validate Windows | validate.yml | Windows WinRM | `windows` |

All use inventory **AAP Lab**. On 01 and 02, tick **Prompt on launch** for *Job type*
so you can choose **Check** (dry run) at launch.

> **Note on site.yml:** it needs both credentials at once, so it can't run as a single AAP
> job template. Use the workflow below instead. site.yml remains for command-line runs.

### Workflow: `Baseline + Validate`

```
            ┌─► 01 - Linux Baseline ───(on success)──► 03a - Validate Linux
  Start ────┤
            └─► 02 - Windows Baseline ─(on success)──► 03b - Validate Windows
```

Create via Templates → Create template → **Create workflow job template**, save,
then open the **Visualizer** to add the nodes. Each job template keeps its own credential.

---

## Running it and what to capture

| # | Action | Expected result | Screenshot |
|---|---|---|---|
| 1 | 01 + 02 with Job type **Check** | Shows what would change; nothing applied | Job output |
| 2 | Launch workflow | All 4 nodes green; 01/02 `changed` > 0 | Workflow diagram + recaps |
| 3 | Launch workflow again | 01/02 `changed=0` (idempotent) | Recaps |
| 4 | Break: `ssh node1 sudo systemctl stop httpd`, run 03a | 03a fails: "One or more baseline services are not running" | Red job |
| 5 | Run 01, then 03a | 01 `changed=1` (httpd restarted); 03a green | Both jobs |
| 6 | View status pages | Hostname, OS, `BASELINE-APPLIED` | Browser |
| 7 | Verbosity **3 (Debug)** on one run | Detailed connection/module output | Job output |
| 8 | Error handling: launch 02 with Extra variables `windows_baseline_features: ["Not-A-Real-Feature"]` | Install step fails, **rescue** runs, job fails with "IIS setup failed at step 'Install IIS...'"; **always** message still prints; recap shows `rescued=1` | Red job output |
| 9 | Run 03b | Fails: LastRunStatus = `FAILED at: Install IIS and its management console` | Red job |
| 10 | Run 02 normally, then 03b | `LastRunStatus` back to `SUCCESS`; 03b green | Both jobs |

| 11 | Show Vault: open `vars/secrets.yml` on GitHub, then the 02 job output | File is unreadable ciphertext; the admin-user task output shows only *"censored due to no_log"* | Both |
| 12 | RDP into win1 as `labadmin` with the vaulted password | Login works | Desktop |

For step 8, tick **Prompt on launch** next to *Variables* (Extra variables) on template 02.

> After pulling these changes, run the workflow once before running 03b on its own:
> 03b now checks `LastRunStatus`, which only exists after 02 has run with the new role.

**Viewing the status pages**
- node1: `ssh -L 8080:172.31.10.27:80 controller`, keep the window open, browse `http://localhost:8080`.
- win1: in an RDP session on win1, browse `http://localhost`.

---

## Starting and stopping the lab

**Stop (end of each session):** EC2 → select all five → Instance state → **Stop** (never Terminate).
Stopped VMs only bill for disks (~250 GB, roughly $20/month).

**Start:**
1. Select all five → Instance state → **Start**.
2. The controller gets a **new public IP**: update `HostName` under `Host controller` in
   `C:\Users\<you>\.ssh\config`. Private IPs, hostnames and the inventory don't change.
3. Wait ~5 minutes for AAP's containers to start. A 502/503 or "no healthy upstream"
   right after starting means it is still coming up.
4. Web UI: `https://<controller public IP>`, or tunnel with
   `ssh -L 8443:localhost:443 controller` and browse `https://localhost:8443`.

**Backups:** AMIs of all five VMs (`aap-lab-verified-*`). Launch from these if anything breaks.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| "Cannot assign multiple credentials of the same type" | One Machine credential per template; use 03a/03b + workflow |
| Project sync fails | Wrong repo URL, or private repo with no Source Control credential |
| `couldn't resolve module ansible.posix.firewalld` | Collection not installed: check the Project sync log for requirements.yml |
| node1 `Permission denied` / `Missing sudo password` | Linux SSH key pasted incompletely, or privilege escalation not `sudo` |
| win1 tries SSH | win1 not in the `windows` group (group vars carry the WinRM settings) |
| win1 `401` / credentials rejected | Wrong password, or `LocalAccountTokenFilterPolicy` not set to 1 on win1 |
| win1 timeout | Security group or Windows Firewall blocking 5986 |
| Validate `uri` step times out | Security group not allowing port 80 between the VMs |
| 503 "no healthy upstream" in the UI | Gateway can't reach a component: AAP still starting, or a blocked port between VMs |
| `Attempting to decrypt but no vault secrets found` | Template 02 is missing the **Capstone Vault** credential |
| `Decryption failed` | Vault credential password doesn't match the one used to encrypt `vars/secrets.yml` |
| Need more detail | Job template → Verbosity **3 (Debug)**, relaunch |

**Logs**
- Job output: controller UI, kept per job (stored in PostgreSQL on db).
- Platform services (controller VM): `podman ps`, then `podman logs <container-name>`.
- Installer: `~/aap-install.log` on the controller.
- Windows: Event Viewer → Applications and Services Logs → Microsoft → Windows → Windows Remote Management.

---

## Issues hit during the build (and fixes)

| Issue | Cause | Fix |
|---|---|---|
| SSH `Permission denied` via jump host | `-i` key applies only to the final hop with `-J` | `~/.ssh/config` with `IdentityFile` + `ProxyJump` |
| Controller couldn't SSH to other VMs | AWS key only on the laptop | Generated a controller key, added it to each VM's `authorized_keys` |
| Installer: `[automationmetrics]` required | New mandatory metrics service in 2.7 | Added the group (on hub) and `automationmetrics_*` variables |
| Installer hung on host-key prompts | Parallel "are you sure?" prompts for new `.lab.local` names | Pre-accepted host keys; cleared stale `~/.ansible/cp` sockets |
| Installer: insufficient RAM | 2.7 requires 16 GB per platform VM | Upgraded the AWS plan; resized controller/hub/db to m7i-flex.xlarge |
| Installer: 503 "no healthy upstream" | Security group blocked the component ports between VMs | Allowed All TCP within the lab security group; reran installer |
