# AAP Capstone: Server Baseline Automation

Applies a standard build to RHEL 9 and Windows Server 2022 servers from one
Ansible Automation Platform 2.7 controller, then validates the result.

## What's here

```
aap-capstone/
├── site.yml                  # runs everything: both baselines, then validation
├── linux_baseline.yml        # Playbook 1: RHEL 9 baseline     (hosts: linux)
├── windows_baseline.yml      # Playbook 2: Windows baseline    (hosts: windows)
├── validate.yml              # Playbook 3: post-run checks     (changes nothing)
├── collections/
│   └── requirements.yml      # ansible.posix, ansible.windows
└── roles/
    ├── linux_baseline/
    │   ├── defaults/main.yml # variables you can override
    │   ├── tasks/main.yml    # packages, services, firewall, user, hardening, web page
    │   ├── handlers/main.yml # restart httpd only when its config changes
    │   └── templates/        # motd.j2, index.html.j2 (Jinja2)
    └── windows_baseline/
        ├── defaults/main.yml
        ├── tasks/main.yml    # IIS, service, folder, local group, registry, web page
        └── templates/        # index.html.j2
```

| Playbook | Does | Shows |
|---|---|---|
| linux_baseline | Installs httpd/firewalld/chrony/vim, starts services, opens http, creates `automation` group + `labadmin` user, sets `ServerTokens Prod`, deploys MOTD + status page | Modules, loops, variables, templates, handlers, `become` |
| windows_baseline | Installs IIS, sets W3SVC to automatic, creates `C:\Automation`, `Automation Operators` group, registry keys, status page | WinRM, `ansible.windows` modules, `register` + `when` |
| validate | Asserts services, user, firewall, registry, folder; fetches each web page **from the controller** and checks for `BASELINE-APPLIED` | `assert`, `uri`, `service_facts`, `delegate_to` |

## Set up in AAP (about 20 minutes)

1. **Push this folder to a Git repo.** A public GitHub repo is simplest; for a
   private repo, add a *Source Control* credential in AAP.
2. **Project:** Automation Execution → Projects → Create
   - Name `Capstone Baseline`, Source control type **Git**, URL = your repo
   - Enable **Update revision on launch**
   - Save. The sync should turn green; it also installs `collections/requirements.yml`.
3. **Job templates:** Automation Execution → Templates → Create job template

   | Name | Playbook | Inventory | Credential(s) |
   |---|---|---|---|
   | `01 - Linux Baseline` | linux_baseline.yml | AAP Lab | Linux SSH |
   | `02 - Windows Baseline` | windows_baseline.yml | AAP Lab | Windows WinRM |
   | `03 - Validate` | validate.yml | AAP Lab | Linux SSH **and** Windows WinRM |
   | `00 - Full Run` (optional) | site.yml | AAP Lab | Linux SSH **and** Windows WinRM |

   Tick **Prompt on launch** next to *Job type* on 01 and 02, so you can choose
   **Check** mode (dry run) when you launch.
4. **Optional, makes a strong demo:** Templates → Create workflow job template
   `Baseline + Validate`: 01 and 02 in parallel, then 03 *on success* of both.

## Run order and evidence (Content Day 1)

| # | Run | What to screenshot |
|---|---|---|
| 1 | 01 + 02 with Job type **Check** | Dry run: what *would* change, nothing applied |
| 2 | 01 + 02 normally | Green job, `changed` > 0 in the recap |
| 3 | 01 + 02 **again** | `changed=0`, which proves idempotency |
| 4 | 03 Validate | Green job with every `assert` "ok" message |
| 5 | Browser: `http://<node1>` and `http://<win1>` (via SSH tunnel or RDP) | The status page on each server |
| 6 | Break something (`ssh node1 sudo systemctl stop httpd`), run 03 | Red job with fail_msg: *the failure is caught* |
| 7 | Run 01 again, then 03 | Ansible repaired it and validation is green again |

Steps 6 and 7 make a good troubleshooting story: drift is detected, then fixed automatically.

## Validate before committing (optional, on the controller)

```bash
sudo dnf install -y ansible-lint git   # if available in your repos
ansible-playbook site.yml --syntax-check -i localhost,
ansible-lint
```

## Troubleshooting quick reference

| Symptom | Likely cause / fix |
|---|---|
| Project sync fails | Wrong repo URL, or private repo with no Source Control credential |
| `couldn't resolve module ansible.posix.firewalld` | Collection not installed: check the Project sync log for requirements.yml |
| node1 `Permission denied` / `Missing sudo password` | Linux SSH credential key incomplete, or privilege escalation not set to sudo |
| win1 tries SSH | win1 not in the `windows` group (group vars carry the WinRM settings) |
| win1 `401` / `credentials were rejected` | Wrong password, or LocalAccountTokenFilterPolicy not set |
| Validate `uri` step times out | Security group doesn't allow port 80 between the VMs |
| Need more detail | Job template → Verbosity **3 (Debug)** and relaunch |

Logs: job output in the controller UI (kept per job); `podman logs automation-controller-task`
on the controller; Event Viewer → Windows Logs → Microsoft → Windows → WinRM on win1.
