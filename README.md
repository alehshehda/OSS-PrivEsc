# OSS-PrivEsc

[![View PDF](https://img.shields.io/badge/View-PDF-blue?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://alehshehda.github.io/OSS-PrivEsc/OSS-PrivEsc.pdf)
[![Download PDF](https://img.shields.io/badge/Download-PDF-success?style=for-the-badge&logo=github&logoColor=white)](https://github.com/alehshehda/OSS-PrivEsc/releases/download/latest/OSS-PrivEsc.pdf)

Technical report and reproducible lab documentation for **Privilege Escalation and System Password Database Protection in Linux** (*Eskalacja uprawnień a ochrona systemowej bazy haseł w systemach Linux*). The project evaluates four Linux local privilege escalation classes in isolated virtual machines against the confidentiality and integrity of `/etc/passwd` and `/etc/shadow`, and verifies concrete mitigations by re-running each exploit.

---

## Case Studies Summary

| Case Study | Classification | Target & Exploit Mechanism | Impact on `/etc/shadow` | Trace Persistence | Verified Mitigation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CS1: Horizontal Escalation** (`user1 -> user2`, Ch. 3) | `CWE-426`, `CWE-427`, `CWE-250`, `T1574.007` | Ubuntu 24.04 LTS (`6.8.0-155-generic`); `6755` SUID/SGID `/usr/local/bin/netbackup` (`user2:user2`) calling `system("backup-helper")` via user-controlled `PATH` | Blocked (`EACCES`); `0640 root:shadow` DAC holds | Payload in `/tmp`; no changes to `/etc/shadow` | Remove SUID/SGID (`chmod -s`) |
| **CS2: Vertical Escalation** (`user -> root`, Ch. 4) | `CVE-2015-8612`, `CWE-94`, `CWE-20`, `T1068` | Ubuntu 14.04.5 LTS (`4.4.0-142-generic`); `blueman 1.23` (`blueman-mechanism`, `EUID = 0`) `eval()` injection in D-Bus `EnableNetwork` (`dhcp_handler`) without Polkit | Full read & write (`UID 0`); extracted `SHA-512-crypt` (`$6$`) hashes | Temporary payload in `/tmp` (deleted after session) | D-Bus `deny` rule for `org.blueman.Mechanism` |
| **CS3: Container Breakout** (`container -> host`, Ch. 5) | `CWE-250`, `T1611` | Ubuntu 26.04.1 LTS (`7.0.0-44-generic`), Docker `29.1.3` (`cgroup2fs`, shared `ext4` for `/` and `/var/lib/docker`); `--cap-add=DAC_READ_SEARCH` + `open_by_handle_at(2)` on `/etc/hosts` (`EXT4_ROOT_INO = 2`, gen `0`) via `vfs_handle_audit.c` | Full read & write (`CAP_DAC_OVERRIDE` in `init_user_ns`); read `yescrypt` + `SHA-512` and appended to host `/etc/shadow` | Persistent write on host `ext4` (`PG_dirty = 1`) | `--cap-drop=ALL --user 1000:1000`, `seccomp-bpf` (`SCMP_ACT_ERRNO`), `userns-remap` (`0 -> 100000`) |
| **CS4: Kernel Exploitation** (`Ring 3 -> Ring 0`, Ch. 6) | `CVE-2022-0847`, `CWE-665`, `T1068` | Ubuntu 22.04.5 LTS (`5.15.20-051520-generic`); missing `buf->flags = 0` in `lib/iov_iter.c` (`copy_page_to_iter_pipe()`, `push_pipe()`), stale `PIPE_BUF_FLAG_CAN_MERGE` via `splice(2)` + `write(2)` on `O_RDONLY` fd (`pagecache_pipe_audit.c` and `/bin/passwd` SUID overwrite) | Indirect full read & write (`UID 0`) via `o+r` `/bin/passwd` in Page Cache; extracted `yescrypt` (`$y$j9T$`) hashes | Volatile Page Cache write (`PG_dirty = 0`, cleared by `vm.drop_caches=3`) | `seccomp-bpf` (`EPERM` on `splice(2)` on `5.15.20`) and patched kernel `5.15.0-203-generic` (`USN-5317-1`, commit `9d2231c5d74e`) |

---

## Key Technical Findings

- **DAC boundaries depend on lower OS layers:** `0640 root:shadow` blocks peer-account access in CS1 (`user1 -> user2`), collapses under `UID 0` or `init_user_ns` capabilities (`CAP_DAC_READ_SEARCH` + `CAP_DAC_OVERRIDE`) in CS2-CS4, and can be bypassed indirectly through world-readable `/etc/passwd` (`0644`) or SUID binaries like `/bin/passwd` (`4755`) under Dirty Pipe.
- **Default hardening leaves specific gaps:** Docker's `docker-default` AppArmor profile does not block `open_by_handle_at(2)`, and `--cap-add=DAC_READ_SEARCH` unlocks a conditional exception in Docker's default `seccomp` profile (CS3). Kernel memory protections (`KASLR`, `NX`, `kptr_restrict=1`) and 37 enforcing AppArmor profiles do not prevent the VFS logic bug in `lib/iov_iter.c` (CS4).
- **Automated version checks are unreliable:** Metasploit's `check` returned a false negative in CS2 (`Unknown session arch`) and a false positive in CS4 on patched Ubuntu `5.15.0-203-generic` because `Rex::Version` compared `5.15.0 < 5.15.25` while ignoring the `-203` ABI suffix. Patch status on backported kernels must be checked via package version (`dpkg -l`) and vendor advisories (USN).
- **Hash strength vs. integrity loss:** `yescrypt` (`$y$j9T$`) raises offline GPU cracking costs compared to `SHA-512-crypt` (`$6$`), but keeping legacy `$6$` accounts undermines `PermitRootLogin prohibit-password` (CS3), and write access to `/etc/shadow`, `/etc/passwd`, or SUID binaries defeats any KDF.
- **Runtime syscall monitoring over disk-only FIM:** Dirty Pipe modifies RAM in the Page Cache without setting `PG_dirty` (`PG_dirty = 0`), leaving no disk-block trace on `ext4`. Detection requires kernel-level auditing (`auditd` or eBPF probes) on `open_by_handle_at`, anomalous `splice` sequences, SUID executions, and `/etc/shadow` writes.

---

## Repository Structure

```text
├── main.tex                                     # Root LaTeX document
├── .github/workflows/compile.yml                # CI workflow building and publishing OSS-PrivEsc.pdf
├── config/
│   ├── metadata.tex                             # Title, authors, supervisor, and section toggles
│   └── theme-pwr.tex                            # University color palette
├── preamble/                                    # Packages, macros (\code, \hash), tables, listings, TikZ styles
├── frontmatter/                                 # Title page and abbreviations list
├── chapters/
│   ├── 1_wstep.tex                              # Problem statement, goals, and 5-stage methodology
│   ├── 2_podstawy_teoretyczne.tex               # Linux privilege model, /etc/shadow, KDFs, and defenses
│   ├── 3_case_study_1_eskalacja_pozioma.tex     # CS1: Horizontal escalation (SUID/SGID + PATH hijacking)
│   ├── 4_case_study_2_eskalacja_pionowa.tex     # CS2: Vertical escalation (blueman D-Bus eval() injection)
│   ├── 5_case_study_3_ucieczka_z_kontenera.tex  # CS3: Container breakout (open_by_handle_at / ext4)
│   ├── 6_case_study_4_eksploatacja_jadra.tex    # CS4: Kernel exploitation (Dirty Pipe / Page Cache)
│   └── 7_podsumowanie.tex                       # Cross-case comparison, findings, and recommendations
├── appendices/
│   ├── a_cs3_kod_zrodlowy.tex                   # Appendix A: vfs_handle_audit.c (CS3)
│   └── b_cs4_kod_zrodlowy.tex                   # Appendix B: pagecache_pipe_audit.c (CS4)
├── bib/                                         # references.bib and plabbrv-fixed.bst
├── images/                                      # TikZ diagrams (theory/, cs1/..cs4/), Affinity icons/, screenshots
└── logos/                                       # University logo assets
```

---

## Compilation

- **GitHub Actions CI:** `.github/workflows/compile.yml` runs `xu-cheng/latex-action@v3` on `main.tex`, outputs `OSS-PrivEsc.pdf`, and publishes it to GitHub Pages and the `latest` release on every push to `main`.
- **Local build (TeX Live with `pdflatex`, `bibtex`, and `latexmk`):**

```bash
latexmk -pdf -bibtex -interaction=nonstopmode main.tex
```

---

## Course & Authors

Developed for the **Operating Systems Security** (*Ochrona Systemów Operacyjnych*) course at **Wrocław University of Science and Technology** (Politechnika Wrocławska), Faculty of Information and Communication Technology, Cybersecurity, **Group 4** (Supervisor: **mgr inż. Adrian Florek**).

| Author | Assigned Case Study | Vector |
| :--- | :--- | :--- |
| **Adam Rola** | Case Study 1: Horizontal Escalation | `user1 -> user2` |
| **Ruslan Hedz** | Case Study 2: Vertical Escalation | `user -> root` |
| **Aleh Shehda** | Case Study 3: Container Breakout | `container -> host` |
| **Aliaksei Lapachuk** | Case Study 4: Kernel Exploitation | `Ring 3 -> Ring 0` |
