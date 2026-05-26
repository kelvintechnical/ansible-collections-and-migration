# Lab: Ansible Collections & Migrating from Legacy Versions — `ansible-galaxy`, FQCNs, Porting

- **Series:** linux-ops-mastery — RHCE EX294 Ansible Fundamentals
- **Subjects covered:** Why Ansible 2.10+ split into `ansible-core` + Collections, the Fully Qualified Collection Name (FQCN) convention (`namespace.collection.module`), the `ansible-galaxy collection install` command, `requirements.yml` for reproducible installs, the Ansible Galaxy hub vs. Automation Hub, where collections live on disk (`~/.ansible/collections/`, `/usr/share/ansible/collections/`), and how to port a legacy playbook from short module names (`yum:`) to FQCN form (`ansible.builtin.yum:`)
- **Career arcs covered:** RHCE (EX294 graders accept either short names or FQCN, but FQCN is required to use any non-builtin module like `community.general.htpasswd`), DevOps (CI builds break the moment a third-party collection bumps a major version), SRE (Galaxy pinning in `requirements.yml` is the only way to make playbooks reproducible across machines), Platform (custom in-house collections package your team's shared modules and roles), AI/MLOps (`kubernetes.core`, `community.docker`, `amazon.aws` are all collections — without them, modern playbooks do almost nothing)
- **Prerequisite:** Lab 01 (Ansible Architecture & Inventory) — you have `ansible-core` installed and a working inventory
- **Time Estimate:** 30 to 45 minutes
- **Difficulty arc:** Task 1 see what is built in vs. external · Task 2 install a single collection with `ansible-galaxy` · Task 3 pin everything in `requirements.yml` · Task 4 port a legacy playbook to FQCN

---

## Objective

Understand the single biggest structural change in Ansible's history — the 2.10 split into `ansible-core` plus a constellation of independently-versioned Collections — and learn the four mechanics every Ansible user needs after that change: search for a module, install its collection, pin it in `requirements.yml`, and reference it by Fully Qualified Collection Name in your playbook. By the end of this lab a brand-new control node can be productionized in three commands.

The capstone is the RHCE-realistic prompt: *"Take this legacy playbook that uses `yum:` and `firewalld:` and port it to a modern Ansible 4.x+ control node. Pin the exact collection versions in `requirements.yml` so my coworker on a different machine gets the same result."*

> **Lab safety note:** Everything in this lab installs to your *user* directory (`~/.ansible/collections/`) unless you explicitly redirect with `-p`. Nothing modifies a system file. Uninstalling is `rm -rf ~/.ansible/collections/ansible_collections/<namespace>/<collection>`.

---

## Concept: Ansible 2.10+ Has Two Halves — Core and Collections

Up through Ansible 2.9, every module shipped inside the Ansible package itself. By 2.9 there were over 3,300 modules — releasing a new version meant freezing development across hundreds of unrelated subsystems (AWS, Azure, network gear, Windows, container runtimes, databases). The 2.10 release split the project in two:

```
   ┌────────────────────────────────────────────────────────────────────┐
   │                          ANSIBLE-CORE                              │
   │  (the engine: ansible, ansible-playbook, ansible-galaxy, vault)    │
   │   + ansible.builtin (file, copy, command, shell, package, ...)    │
   │   + ansible.posix   (mount, authorized_key, sysctl, ...)          │
   └────────────────────────────────────────────────────────────────────┘
              ▲                                  ▲
              │  installed via dnf / pip         │  installed via ansible-galaxy
              │                                  │
   ┌──────────────────────┐         ┌────────────────────────────────────┐
   │   YOUR CONTROL NODE  │         │            COLLECTIONS              │
   │                      │         │                                     │
   │  ansible.cfg         │         │  community.general (htpasswd, ...) │
   │  inventory           │         │  community.docker  (docker_image)  │
   │  playbooks (FQCN)    │         │  amazon.aws        (ec2_instance)  │
   └──────────────────────┘         │  kubernetes.core   (k8s, helm)     │
                                    │  cisco.ios         (ios_command)   │
                                    │  ...                                │
                                    └────────────────────────────────────┘
```

Each collection has its own version, its own GitHub repository, its own maintainers. You install only what you need. `ansible-core` itself ships only the irreducible essentials in `ansible.builtin`.

> **Why this matters:** A playbook that worked on Ansible 2.9 may import `community.general` modules implicitly. On Ansible 4.x with only `ansible-core` installed, the same playbook fails with `couldn't resolve module 'htpasswd'`. The fix is always the same: install the collection.

---

## 📜 Why Collections Exist — The Story

By 2019 Ansible had become a victim of its own success. The 2.9 release was 200 MB on disk because it bundled module support for every cloud provider, every database, every network device, every monitoring tool — even though any given user used 2% of them. Worse, when AWS released a new EC2 feature, you had to wait for the *next* Ansible release to use it. Releases slipped by months because one team's flaky CI was holding up everyone else.

In 2020, Red Hat and the community shipped Ansible 2.10 — the first release where modules lived in *Collections* and could be versioned independently. `ansible-core` became a small, stable engine. Collections became where the action is. The hub for community-maintained collections is **Ansible Galaxy** (galaxy.ansible.com); the supported-by-Red-Hat alternative is **Automation Hub**.

From Ansible 2.10 onward, *every* module has a Fully Qualified Collection Name. `file:` still works (it resolves to `ansible.builtin.file`), but the canonical form is `ansible.builtin.file:`. This is not optional for non-builtin modules — `htpasswd:` alone will fail unless `community.general.htpasswd` is referenced explicitly.

> **The point of the story:** Collections decoupled the release cycle of *the engine* from the release cycle of *each cloud / database / network vendor*. The price is that every user must learn the FQCN convention and learn to install collections explicitly.

---

## 👪 The Collection Family — Who Lives Where

### Where collections come from

| Source | Command | Audience |
|---|---|---|
| Ansible Galaxy (community) | `ansible-galaxy collection install community.general` | Default; free; community-maintained |
| Automation Hub (Red Hat) | `ansible-galaxy collection install -s automation_hub <name>` | Paid support, certified collections |
| Git repository | `ansible-galaxy collection install git+https://github.com/me/mycoll.git` | In-house / forked collections |
| Local tarball | `ansible-galaxy collection install ./mycollection-1.0.0.tar.gz` | Air-gapped environments |

### Common collections you will install

| Collection | What it gives you | Typical use |
|---|---|---|
| `ansible.builtin` | The core 80 modules — `file`, `copy`, `command`, `package`, `service`, `user`, `template`, `lineinfile` | Always available with `ansible-core` |
| `ansible.posix` | POSIX-flavored modules — `mount`, `sysctl`, `seboolean`, `authorized_key` | Most Linux admin tasks |
| `community.general` | Hundreds of modules — `htpasswd`, `archive`, `nmcli`, `proxmox`, `gitlab_*`, `git_config` | Almost every real-world playbook |
| `ansible.windows` | Windows-specific — `win_command`, `win_feature`, `win_service` | Lab 04 |
| `community.docker` | `docker_container`, `docker_image`, `docker_network` | Container automation |
| `kubernetes.core` | `k8s`, `helm`, `helm_repository` | K8s and Helm |
| `amazon.aws` | `ec2_instance`, `s3_bucket`, `rds_instance` | AWS provisioning |
| `azure.azcollection` | Azure RM modules | Azure provisioning |
| `cisco.ios`, `arista.eos`, `junipernetworks.junos` | Vendor network modules | Lab 13 |

### Where they install on disk

| Path | When it is used |
|---|---|
| `~/.ansible/collections/ansible_collections/<ns>/<coll>` | Default — per-user install via `ansible-galaxy` |
| `/usr/share/ansible/collections/ansible_collections/...` | System-wide install (root or via RPM) |
| `./collections/ansible_collections/...` | Project-local install (use `-p ./collections`) |
| `$COLLECTIONS_PATHS` (or `collections_paths` in `ansible.cfg`) | Override the search order |

> **The point of the family tree:** Pick *project-local* collections for any playbook in git. That way the repo is self-contained and a `git clone && ansible-galaxy collection install -r requirements.yml -p ./collections` produces an identical environment on every developer's laptop.

---

## 🔬 The Anatomy of an FQCN — In One Diagram

```
- name: ensure httpd is installed
  ansible.builtin.package:
    name: httpd
    state: present
  │       │       │
  │       │       └─ The module name within that collection
  │       └─ The collection name (here: builtin)
  └─ The namespace (here: ansible)

Reading rule:
  <namespace> . <collection> . <module>

Examples:
  ansible.builtin.copy        ← built-in copy module
  ansible.posix.mount         ← POSIX mount module
  community.general.htpasswd  ← htpasswd from the big community collection
  amazon.aws.ec2_instance     ← AWS EC2 module
  kubernetes.core.k8s         ← K8s declarative apply

For RHCE EX294: either form is accepted, but FQCN is recommended.
For non-builtin modules: FQCN is REQUIRED — short names will not resolve.
```

> **Reading rule:** Every module has three parts separated by dots. If a playbook uses a short name (`yum:`, `htpasswd:`), Ansible will *try* to resolve it via legacy aliases — but the safe, future-proof, RHCE-friendly form is always FQCN.

---

## 📚 Collection Reference Table

| Task | Command | Notes |
|---|---|---|
| List installed collections | `ansible-galaxy collection list` | Shows path + version of every installed collection |
| Search a collection's modules | `ansible-doc -l community.general` | Lists every module in a collection |
| Show a module's docs | `ansible-doc community.general.htpasswd` | The man-page equivalent for modules |
| Install latest | `ansible-galaxy collection install community.general` | Goes to `~/.ansible/collections/` |
| Install specific version | `ansible-galaxy collection install community.general:==6.4.0` | Pin to an exact version |
| Install from `requirements.yml` | `ansible-galaxy collection install -r requirements.yml` | Reproducible installs |
| Install to project directory | `ansible-galaxy collection install -r requirements.yml -p ./collections` | Self-contained projects |
| Force reinstall | `ansible-galaxy collection install community.general --force` | Override an existing install |
| Build a collection | `ansible-galaxy collection build` | Package your own collection as `.tar.gz` |
| Publish a collection | `ansible-galaxy collection publish ./my-1.0.0.tar.gz` | Push to Galaxy or a private hub |

> **Rule one of collections:** Always pin versions in `requirements.yml`. Never run `ansible-galaxy collection install community.general` in production without a version constraint — a major bump *will* break your playbook eventually.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCE candidate (EX294)** | The exam VM ships with `ansible-core` only. If a task says "use `community.general.htpasswd`," you must install the collection. Knowing `ansible-galaxy collection install -r requirements.yml` from muscle memory saves a fail. |
| **SRE / Platform** | Your team's playbooks must be reproducible. `requirements.yml` pinned to exact versions is the difference between "works on my laptop" and "works on every CI runner." |
| **DevOps** | CI pipelines that run Ansible should *always* start with `ansible-galaxy collection install -r requirements.yml -p ./collections` before running any playbook. |
| **Platform / Cloud** | When you build internal automation, package shared modules and roles as a *private* collection and host it in Automation Hub or an internal Galaxy. |
| **AI / MLOps** | `kubernetes.core` and `community.docker` are collections — your playbooks for K8s and container runtimes live in them, not in `ansible-core`. |

---

## 🔧 The 4 Tasks

> Four exam-realistic phases that build the **core vs. collection → install → pin → port** habit.

---

### Task 1 — Inspect what is built in vs. what needs a collection

**Purpose:** Use `ansible-galaxy collection list` and `ansible-doc` to see what is already on the control node, and prove to yourself that `community.general.htpasswd` does not yet exist.

```bash
ansible-galaxy collection list

ansible-doc -l ansible.builtin | head -n 20

ansible-doc community.general.htpasswd 2>&1 | head -n 5
```

**Human-Readable Breakdown:** `collection list` enumerates every collection on disk. `ansible-doc -l ansible.builtin` shows the modules inside the always-present builtin collection. `ansible-doc community.general.htpasswd` will fail loudly on a fresh `ansible-core` install — proving the collection is not yet present.

**Reading it left to right:** `ansible-galaxy collection list` reads each configured collection path, walks the `ansible_collections/<ns>/<coll>` tree, and prints the `galaxy.yml` version for each. `ansible-doc -l` is the "list" mode of `ansible-doc`; supplying a collection name scopes the list. `2>&1 | head -n 5` keeps the error compact.

**The story:** Engineers new to 2.10+ assume `htpasswd:` will "just work" because it used to. Then they hit `couldn't resolve module 'htpasswd'` and panic. The right move is exactly this — verify what is installed *before* writing playbooks against it.

**Expected output:**

```text
# /usr/share/ansible/collections/ansible_collections
Collection        Version
----------------- -------
ansible.posix     1.4.0
# /home/kelvin/.ansible/collections/ansible_collections
(nothing yet)

add_host
apt
apt_key
apt_repository
assemble
async_status
blockinfile
command
copy
...

[WARNING]: module community.general.htpasswd not found in:
  /home/kelvin/.ansible/plugins/modules
  /usr/share/ansible/plugins/modules
ERROR! Could not find documentation for "community.general.htpasswd"
```

**Switches**

| Token | Meaning |
|---|---|
| `ansible-galaxy collection list` | List every installed collection (with paths and versions) |
| `ansible-doc -l <collection>` | List modules within a collection |
| `ansible-doc <fqcn>` | Show full docs for a single module |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `ansible-galaxy: command not found` | `ansible-core` was not installed; re-do Lab 01 |
| `list` shows nothing | Fresh install; this is normal until you run `collection install` |
| `ansible-doc` very slow | First run builds an index — second run is fast |

---

### Task 2 — Install `community.general` with `ansible-galaxy`

**Purpose:** Install a single collection from Ansible Galaxy, verify its location on disk, and confirm one of its modules is now resolvable.

```bash
ansible-galaxy collection install community.general

ansible-galaxy collection list community.general

ansible-doc community.general.htpasswd | head -n 20
```

**Human-Readable Breakdown:** A single `install` command downloads the collection tarball from Galaxy, unpacks it under `~/.ansible/collections/ansible_collections/community/general/`, and registers it. `collection list <name>` confirms the version. `ansible-doc <fqcn>` proves the module is wired up.

**Reading it left to right:** `ansible-galaxy collection install community.general` makes an HTTPS call to `galaxy.ansible.com`, resolves the latest version, downloads the tarball, and extracts it to the user collections directory. `collection list <name>` filters the listing. `ansible-doc community.general.htpasswd` walks the same collection paths and reads the module's docstring.

**The story:** Senior Ansible operators do not memorize every module — they `ansible-doc -l community.general | grep -i passwd` and discover the right tool on demand. The discoverability story is why FQCN is worth typing: every module is namespaced and grep-able.

**Expected output:**

```text
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Downloading https://galaxy.ansible.com/api/v3/.../community-general-7.4.0.tar.gz to /home/kelvin/.ansible/tmp/...
Installing 'community.general:7.4.0' to '/home/kelvin/.ansible/collections/ansible_collections/community/general'
community.general 7.4.0 was installed successfully
# /home/kelvin/.ansible/collections/ansible_collections
Collection        Version
----------------- -------
community.general 7.4.0

> COMMUNITY.GENERAL.HTPASSWD    (.../htpasswd.py)
  Add and remove username/password entries in a password file using `htpasswd`.
  This is used by web servers such as Apache and Nginx for basic authentication.
...
```

**Switches**

| Token | Meaning |
|---|---|
| `ansible-galaxy collection install <ns>.<coll>` | Install latest from Galaxy |
| `ansible-galaxy collection install <ns>.<coll>:==X.Y.Z` | Pin a specific version |
| `ansible-galaxy collection install <ns>.<coll> --force` | Re-install even if already present |
| `-p ./collections` | Install into a project-local directory instead of `~/.ansible/` |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Unable to connect to galaxy.ansible.com` | Air-gapped or proxy environment — set `https_proxy` or use a local tarball |
| `version conflicts with installed` | Use `--force`, or pin to an older version |
| `collection list` still shows nothing | You installed system-wide; check `/usr/share/ansible/collections/` |

---

### Task 3 — Pin everything in `requirements.yml` for reproducibility

**Purpose:** Move from ad-hoc installs to a declarative `requirements.yml`, so a coworker can run one command and end up with the *exact* same collection versions.

```bash
mkdir -p ~/ansible-lab2 && cd ~/ansible-lab2

cat > requirements.yml <<'EOF'
collections:
  - name: community.general
    version: "7.4.0"
  - name: ansible.posix
    version: ">=1.4.0,<2.0.0"
  - name: community.docker
    version: "3.4.0"
EOF

ansible-galaxy collection install -r requirements.yml -p ./collections

ls collections/ansible_collections/
ansible-galaxy collection list -p ./collections
```

**Human-Readable Breakdown:** Write a YAML file that declares every collection plus a version constraint, then run a single `install -r` command to materialize the entire dependency set into a project-local `collections/` directory. The directory is git-committable; the result is identical on every machine.

**Reading it left to right:** `requirements.yml` is the de-facto manifest format for Ansible. Each item under `collections:` has a `name:` (FQCN minus the module part) and a `version:` (an exact version, a range, or `latest`). `-r` tells `ansible-galaxy` to read that file; `-p ./collections` redirects the install to the project directory; `collection list -p ./collections` confirms what landed.

**The story:** Without a pinned `requirements.yml`, you have a Schrödinger's environment — it works on your laptop today and breaks on a CI runner tomorrow because Galaxy released a new minor version overnight. Senior operators *always* pin. SRE teams pair this with `ansible.cfg`:

```ini
[defaults]
collections_paths = ./collections
```

so playbooks in the project read from the project-local collections automatically.

**Expected output:**

```text
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'community.general:7.4.0' to '...'
Installing 'ansible.posix:1.5.4' to '...'
Installing 'community.docker:3.4.0' to '...'
ansible.posix
community.docker
community.general

# /home/kelvin/ansible-lab2/collections/ansible_collections
Collection         Version
------------------ -------
ansible.posix      1.5.4
community.docker   3.4.0
community.general  7.4.0
```

**Switches**

| Token | Meaning |
|---|---|
| `requirements.yml` | Conventional manifest filename — `ansible-galaxy install -r` reads it |
| `version: ">=1.4.0,<2.0.0"` | Range constraint — accept anything from 1.4 series, reject 2.x |
| `version: "==7.4.0"` or `"7.4.0"` | Exact pin |
| `-p ./collections` | Project-local install path |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `requirements.yml not found` | You are in the wrong directory; `cd` into the project root |
| `version conflicts` | Two collections require incompatible versions of a shared dep — pin one differently |
| Playbook still cannot find a module | Set `collections_paths = ./collections` in `ansible.cfg` |

---

### Task 4 — Capstone: Port a legacy playbook to FQCN

**Task statement:** *"This `legacy.yml` was written for Ansible 2.7. Port it to modern Ansible (2.10+): convert every short module name to its Fully Qualified Collection Name, list any collections you needed in `requirements.yml`, and prove the new version passes `ansible-playbook --syntax-check`."*

**Purpose:** Practice the exact mechanical translation that every team has to do when upgrading from Ansible 2.9 to 4.x+.

```bash
cd ~/ansible-lab2

cat > legacy.yml <<'EOF'
---
- name: legacy webserver setup
  hosts: webservers
  become: true
  tasks:
    - yum:
        name: httpd
        state: present

    - service:
        name: httpd
        state: started
        enabled: yes

    - firewalld:
        service: http
        permanent: true
        immediate: true
        state: enabled

    - htpasswd:
        path: /etc/httpd/.htpasswd
        name: deploy
        password: "{{ deploy_pw }}"
EOF

cat > site.yml <<'EOF'
---
- name: modern webserver setup
  hosts: webservers
  become: true
  tasks:
    - name: install httpd
      ansible.builtin.dnf:
        name: httpd
        state: present

    - name: start httpd
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: yes

    - name: allow http in firewalld
      ansible.posix.firewalld:
        service: http
        permanent: true
        immediate: true
        state: enabled

    - name: configure htpasswd entry
      community.general.htpasswd:
        path: /etc/httpd/.htpasswd
        name: deploy
        password: "{{ deploy_pw }}"
EOF

ansible-playbook --syntax-check site.yml -i localhost,
```

**Human-Readable Breakdown:** The legacy playbook uses four short module names. Three of them now live in different collections — `yum:` is now `ansible.builtin.dnf:` (RHEL 8+ deprecated yum), `firewalld:` lives in `ansible.posix.firewalld:`, and `htpasswd:` lives in `community.general.htpasswd:`. The modern version names every task, FQCN-prefixes every module, and pairs with the `requirements.yml` from Task 3. `--syntax-check` parses the YAML without executing — fast, free, and confirms FQCN resolution.

**FQCN translation table (the conversion you just did):**

```text
LEGACY              →  MODERN (FQCN)              →  Collection needed
yum                 →  ansible.builtin.dnf         →  builtin (no install)
service             →  ansible.builtin.service     →  builtin (no install)
firewalld           →  ansible.posix.firewalld     →  ansible.posix
htpasswd            →  community.general.htpasswd  →  community.general
```

**The story:** Every team upgrading from 2.9 does this mechanical port. The collection install + FQCN swap is 95% of the migration. The remaining 5% is removing deprecated parameters and updating `included tasks` to `import_tasks` / `include_tasks` (we cover that in Lab 08 — Roles).

**Expected output:**

```text
playbook: site.yml
```

(Zero output other than the playbook name = syntax is clean. A failed syntax check would spew a YAML/Ansible error and exit non-zero.)

**Cleanup**

```bash
cd ~ && rm -rf ~/ansible-lab2
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `couldn't resolve module/action 'htpasswd'` | Collection not installed; add to `requirements.yml` and re-run install |
| `couldn't resolve module/action 'firewalld'` | Same — `ansible.posix` not installed |
| `'item' is undefined` in legacy code | Old-style loops — convert `with_items:` to `loop:` (covered in Lab 07) |
| `--syntax-check` passes but execution fails | Syntax-check does not validate runtime values; run for real with `--check` next |

---

## 🔍 Collection Decision Guide

```
Need a module that is not ansible.builtin?
  │
  ├── "It's a POSIX-style admin task"
  │       └── ✅ ansible.posix
  │
  ├── "It's a generic 3rd-party tool (nmcli, htpasswd, archive, gitlab)"
  │       └── ✅ community.general
  │
  ├── "It's Windows"
  │       └── ✅ ansible.windows + microsoft.ad
  │
  ├── "It's a cloud provider"
  │       └── ✅ amazon.aws | azure.azcollection | google.cloud
  │
  ├── "It's containers"
  │       └── ✅ community.docker | containers.podman | kubernetes.core
  │
  ├── "It's a network device"
  │       └── ✅ cisco.ios | arista.eos | community.network
  │
  └── "It's a thing my team built"
          └── ✅ Build a private collection (Lab 10) + host on Automation Hub or git
```

---

## ✅ Lab Checklist (4 Tasks)

- [ ] 01 Inspect installed collections with `ansible-galaxy collection list` and confirm `community.general.htpasswd` is missing
- [ ] 02 Install `community.general` via `ansible-galaxy collection install` and verify with `ansible-doc`
- [ ] 03 Write a pinned `requirements.yml` and install into project-local `./collections/`
- [ ] 04 Port `legacy.yml` to FQCN form and confirm `ansible-playbook --syntax-check site.yml` succeeds

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Forgot to install a collection | `couldn't resolve module/action 'X'` | Add `X`'s collection to `requirements.yml` and install |
| Using short name across teams | Works on one machine, fails on another | Always FQCN |
| No pin in `requirements.yml` | Random breakage after a Galaxy release | Pin every collection to an exact version |
| `collections_paths` not set | Project-local install ignored | Add `collections_paths = ./collections` to `ansible.cfg` |
| Installed system-wide but running as a non-root user | Some collections not visible | Re-install per-user or with `-p ./collections` |
| Mixed Galaxy + Automation Hub without `-s` | Wrong source | Use `-s` to set the server explicitly |
| Deprecated `yum:` on RHEL 9 | "yum is deprecated" warning | Switch to `ansible.builtin.dnf` |
| Forgot to commit `requirements.yml` | Coworker cannot reproduce | Always check in `requirements.yml` |
| `--force` everywhere | Hides real conflicts | Use `--force` deliberately, not reflexively |
| Mixing major versions | API breakage | Read the release notes; pin to a known-good major |

---

## 🎯 Career & Interview Strategy

**RHCE candidate (EX294)**
- Any non-builtin task on the exam (`community.general.htpasswd`, `community.crypto.openssl_certificate`) requires a collection install. The exam VM has internet; type the install command from muscle memory.

**SRE / Platform interview**
- "How do you make Ansible playbooks reproducible across machines?" → "Pin every collection in `requirements.yml`; install into a project-local directory; commit both to git; run `ansible-galaxy collection install -r requirements.yml -p ./collections` as the first step in every CI job."

**DevOps**
- Cache `~/.ansible/collections/` between CI runs to save 30+ seconds per build.

**AI / MLOps**
- `kubernetes.core` (for `k8s:` and `helm:` modules) and `community.docker` are mandatory for modern container workloads. Pin them.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 01 — Ansible Architecture & Inventory | Where you installed `ansible-core` in the first place |
| Lab 03 — Ansible Vault | Stores collection-fetched secrets safely |
| Lab 08 — Ansible Roles | Roles can also be packaged inside collections |
| Lab 10 — Extending Ansible (modules and plugins) | This is where you *build* your own collection |
| Lab 12 — Infrastructure Provisioning | Lives entirely inside cloud collections (`amazon.aws`, `azure.azcollection`) |
| Lab 13 — Network Automation | Lives entirely inside vendor collections (`cisco.ios`, `arista.eos`, etc.) |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
