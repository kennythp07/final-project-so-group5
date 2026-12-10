# INDIVIDUAL PORTFOLIO - OPERATING SYSTEMS FINAL PROJECT

## 1. Student and Project Identity
- Full Name: Kenny Tanna Haholongan Pandia
- NIM: 2510512027
- Class / Group: PBI - Group 05
- Role: Member 5 (Concurrency Synchronization, Reporting, and Docker Read-Only Isolation)
- Project Title: Option 5A - Linux Automated Backup and Data Recovery System

## 2. Project Origin and Group Members
- Main Group Repository URL: https://github.com/Adissosis/final-project-so-group5
- Group 05 Members:
  1. Adis Fawaz Guspandi (2510512055) - Member 1: Source and parameter validation (`scripts/01_validate.sh`)
  2. Hafiz Muhammad Shahzaib (2510512901) - Member 2: `.tar.gz` archive creation and file permissions (`scripts/02_archive.sh`)
  3. Zaidan Rasyid Prihantoro (2510512088) - Member 3: SHA-256 checksum generation and verification (`scripts/03_verify.sh`)
  4. Edwardus Jonathan Immanuel (2510512113) - Member 4: Data recovery and restore to test directory (`scripts/04_restore.sh`)
  5. Kenny Tanna Haholongan Pandia (2510512027) - Member 5: `flock` synchronization, logging, reporting, and Docker (`scripts/05_manager.sh`)

## 3. Personal Contribution
1. Concurrency Control (`flock -n`): Implemented exclusive non-blocking advisory locking in `scripts/05_manager.sh` using file descriptor `200` on `/tmp/backup_5a.lock` so overlapping runs reject cleanly with `exit 6` instead of corrupting shared backups or reports.
2. End-to-End Pipeline Orchestration: Chained `01_validate.sh`, `02_archive.sh`, and `03_verify.sh` (`generate` and `check`) sequentially while propagating module-specific non-zero exit codes (`2`, `3`, `4`).
3. Automated Operational Reporting: Generated and updated `output/laporan.txt` with timestamp, executing user, PID, source directory, archive name, archive size, SHA-256 checksum, verification status, and destination archive history.
4. Docker Read-Only Bind Mount Verification: Verified isolated report inspection via `alpine:3.20` (`--mount type=bind,src="$(pwd)/output",dst=/data,readonly`), proving read access (`exit 0`), write rejection (`exit 1`), and unchanged host `sha256sum`.
5. H-7 Integration & Concurrency Testing: Executed and recorded live terminal evidence for `flock` lock conflict (`exit 6`) and Docker read-only isolation in `evidence/bukti_05_lock_docker.txt`.
6. Final Report Writing & Compilation: Authored Chapter III (`3.5a–3.5c` and `3.5d` with Adis), Chapter IV (`4.3`), Chapter V (`TC-05` and `TC-06` with Adis), and compiled Chapter VIII (References and Appendices A–D).

## 4. Git Contribution Evidence
- Script Creation Commit: https://github.com/Adissosis/final-project-so-group5/commit/3c31db5
- Script Rename Commit: https://github.com/Adissosis/final-project-so-group5/commit/5884255
- H-7 Test Proof Commits: https://github.com/Adissosis/final-project-so-group5/commit/598091d and https://github.com/Adissosis/final-project-so-group5/commit/f5ab260
- Script File URL: https://github.com/Adissosis/final-project-so-group5/blob/main/scripts/05_manager.sh
- Main Integration Reference: `17331c6` (`Adding the right Final Project Report.` — includes `docs/Final_Report_OS_5A_PBI_Group05.pdf`)
- Evidence Files: `scripts/05_manager.sh`, `evidence/bukti_05_lock_docker.txt`, `output/laporan.txt`

## 5. Individual Test Scenarios (Positive and Negative)

### A. Positive Scenarios (+)
- Objective: Confirm normal single-process backup orchestration (`exit 0`) with summary generation (`output/laporan.txt`) and read-only report inspection from an `alpine:3.20` Docker container (`exit 0`).
- Prerequisites: `./tests/setup_dummy.sh` populated 3 files in `tests/data_dummy`, `/tmp/backup_5a.lock` is free, and Docker image `alpine:3.20` is pulled on the Ubuntu VM.
- Test Commands:

```bash
./scripts/05_manager.sh tests/data_dummy backups
echo $?
sha256sum output/laporan.txt
sudo docker run --rm --mount type=bind,src="$(pwd)/output",dst=/data,readonly alpine:3.20 cat /data/laporan.txt
echo $?
```

- Actual Result: Process 1 (`User:kenny`, `PID:2268`) acquired the `flock` lock, created `backups/backup_20261208_183805.tar.gz` (`4.0K`, SHA-256 `d216ac91727e6ac4ba95ee83ce78eb6e7dcc9bde0297b288705d3f0811a64d19`), passed verification (`PID:2337`), updated `output/laporan.txt`, and exited with `0`. Docker `cat /data/laporan.txt` printed the full report and returned `exit 0`.

### B. Negative Scenarios (-)
- Objective: Confirm immediate rejection of concurrent backup execution (`exit 6`) and rejection of write attempts inside the read-only Docker bind mount (`exit 1`) without altering the host report checksum.
- Prerequisites: Process 1 is running `./scripts/05_manager.sh tests/data_dummy backups 8 &` while holding FD `200` on `/tmp/backup_5a.lock`, and host `sha256sum output/laporan.txt` is recorded beforehand.
- Test Commands:

```bash
./scripts/05_manager.sh tests/data_dummy backups 8 &
PID1=$!
sleep 2
./scripts/05_manager.sh tests/data_dummy backups 0
echo $?
wait $PID1
sudo docker run --rm --mount type=bind,src="$(pwd)/output",dst=/data,readonly alpine:3.20 sh -c 'echo "uji perubahan" >> /data/laporan.txt'
echo $?
sha256sum output/laporan.txt
```

- Actual Result: Process 2 (`User:kenny`, `PID:2286`) logged `[ERROR] Lock Conflict: Another backup process is already running! Duplicate execution rejected.` and exited with `6` while Process 1 (`PID:2268`) completed normally with `0`. Docker write attempt failed with `sh: can't create /data/laporan.txt: Read-only file system` (`exit 1`), and `sha256sum output/laporan.txt` remained identical (`24a6a798034d5be74d3a580cc84098e131e57d34b9fe3c7077251f1d71522331`) before and after container execution.

## 6. Operating Systems Concept Analysis
1. Scheduling Scope (Honest Boundary): `scripts/05_manager.sh` orchestrates modules sequentially at the application layer and does not modify the Linux kernel CPU scheduler (CFS/EEVDF). The kernel schedules the parent shell and child processes (`tar`, `gzip`, `sha256sum`, `flock`) across CPU time slices.
2. Synchronization and Critical Section (`flock`): Both `backups/` and `output/laporan.txt` form a shared critical section where concurrent overwrites (`cat << EOF > "$REPORT_FILE"`) would cause race conditions. Binding FD `200` to `/tmp/backup_5a.lock` with `flock -n 200` enforces mutual exclusion without busy-waiting, and the kernel automatically releases FD `200` upon process termination.
3. Deadlock Prevention by Design (4 Coffman Conditions): The system is not a runtime deadlock detector; rather, it prevents deadlock structurally. Mutual Exclusion holds on `/tmp/backup_5a.lock`, while Hold and Wait and Circular Wait are eliminated because only one lock is ever requested using non-blocking `-n` (`exit 6` immediately on contention).
4. Container Read-Only Bind Mount (`alpine:3.20`): An image (`alpine:3.20`) is a static immutable template, whereas `--rm` launches an ephemeral isolated container and cleans it up on exit. Binding `output/` to `/data` with `readonly` makes the Linux kernel VFS reject container writes (`EROFS`, `exit 1`). This proves read-only enforcement on that specific bind mount, not comprehensive container security hardening.

## 7. Technical Obstacles and Solutions
1. Missing Evidence File Before Commit: Running `git add evidence/bukti_05_lock_docker.txt` initially failed (`fatal: pathspec ... did not match any files`) before the test output was captured. Solved by refreshing `sudo -v`, creating `evidence/`, and piping the full `flock` + Docker test block directly through `2>&1 | tee evidence/bukti_05_lock_docker.txt`.
2. GitHub HTTPS Password Authentication Error: Pushing from the Ubuntu VM failed with `Password authentication is not supported for Git operations`. Solved by creating a GitHub Personal Access Token (`repo` scope) and storing credentials via `git config --global credential.helper store`.
3. Deterministic Concurrency Testing: Normal dummy backups complete in under one second, making manual lock collision hard to observe. Solved by adding an optional `SIMULATE_DELAY` parameter (`$3`) in `05_manager.sh` so Process 1 holds FD `200` for 8 seconds while Process 2 reliably tests `flock -n` (`exit 6`).

## 8. Learning Reflection
1. Mastered: File-descriptor advisory locking (`exec 200>"$LOCK_FILE"`, `flock -n 200`), Coffman deadlock prevention analysis, Bash pipeline exit-code propagation, Docker bind mount `readonly` isolation, and Git collaboration workflows.
2. Next to Learn: Automated scheduling via `systemd` timers or `cron` with lock-timeout alerts, rootless Docker with seccomp/AppArmor profiles, and automated Bats/CI regression testing for shell pipelines.
