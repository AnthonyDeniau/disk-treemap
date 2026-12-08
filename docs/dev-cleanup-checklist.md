# Developer Disk Cleanup Checklist

`disk-treemap` helps you **see** where your storage went without modifying anything.
Once you have generated a report and spotted the largest consumers, use this checklist
and companion toolset to reclaim space safely — especially on developer machines running
iOS/Xcode, Web, container, and AI coding-agent workflows.

> **Core rule:** audit in read-only mode first, delete only 100% regenerable artifacts
> automatically, and explicitly review anything that could hold uncommitted work,
> local databases, archives, or downloaded models.

---

## 1. Measure baseline & install companion tools

Check real available space before and after cleanup so you know whether reclaimed blocks
actually returned to the filesystem:

```sh
# Cross-platform
df -h /

# macOS (APFS container free space vs. volume usage)
diskutil info /System/Volumes/Data | grep -E "Container Total|Container Free|Volume Used"
```

### Recommended companion tools

| Tool | Role | Install |
| --- | --- | --- |
| **`disk-treemap`** | Visual offline HTML treemap to spot unexpected folders quickly | `uv tool install 'git+https://github.com/AnthonyDeniau/disk-treemap@v0.1.0'` |
| **`ncdu`** | Fast interactive terminal disk usage explorer | `brew install ncdu` / `sudo apt install ncdu` |
| **`npkill`** | Interactive finder & remover for stale `node_modules` | `npm install -g npkill` (or `npx npkill`) |
| **`DevCleaner for Xcode`** | Safe GUI cleaner for Xcode caches, DeviceSupport & Archives (macOS) | `brew install --cask devcleaner` |

---

## 2. Guardrails (never auto-delete)

- [ ] Never bulk-delete `~/Library/Caches` or `~/.cache` (target specific regenerable subdirectories instead).
- [ ] Never remove a `git worktree` that has uncommitted files (`git status --porcelain` non-empty) or unmerged/unpushed commits.
- [ ] Never pass `--volumes` to `docker system prune` unless you explicitly want to destroy unattached local databases.
- [ ] Never auto-delete Xcode `Archives`, local AI model weights, or active `/tmp` directories modified during a running session.

---

## 3. Audit & cleanup checklist by ecosystem

### A. Xcode, Swift & iOS (macOS)

**Safe to clean (100% regenerable)**

- [ ] Global Xcode `DerivedData`:
  ```sh
  rm -rf ~/Library/Developer/Xcode/DerivedData/*
  ```
- [ ] Project- or worktree-local `DerivedData` and SwiftPM `.build` directories (verify `git ls-files` is empty and no build is running):
  ```sh
  find ~/Projects -maxdepth 5 -type d \( -name DerivedData -o -name .build \) -prune
  ```
- [ ] CoreDevice physical-device install deltas (Xcode 16+ silently accumulates multi-GB caches here):
  ```sh
  du -sh ~/Library/Containers/com.apple.CoreDevice.CoreDeviceService/Data/Library/Caches/AppInstallationBinaryDeltas
  rm -rf ~/Library/Containers/com.apple.CoreDevice.CoreDeviceService/Data/Library/Caches/AppInstallationBinaryDeltas/*
  ```
- [ ] SwiftPM, CocoaPods, Xcode, and Clang module caches:
  ```sh
  rm -rf ~/Library/Caches/org.swift.swiftpm ~/Library/Caches/CocoaPods ~/Library/Caches/com.apple.dt.Xcode/*
  rm -rf "$(dirname "$TMPDIR")/C/clang"
  ```
- [ ] Unavailable simulator devices:
  ```sh
  xcrun simctl delete unavailable
  ```

**Review before deleting**

- [ ] **Simulator runtimes** (`xcrun simctl runtime list` — remove obsolete OS versions via `xcrun simctl runtime delete <id>`).
- [ ] **Active simulator devices** (`xcrun simctl list devices` — keep only the devices you actually test on; `xcrun simctl delete <udid>` or `xcrun simctl erase <udid>`).
- [ ] **Xcode Archives** (`~/Library/Developer/Xcode/Archives`) and **iOS DeviceSupport** (`~/Library/Developer/Xcode/iOS DeviceSupport`) — inspect and clean selectively with `DevCleaner.app`.
- [ ] **QA artifacts & `.xcresult` bundles** inside project folders or `~/Library/Logs/`.

---

### B. Web, Package Managers & Toolchains

**Safe to clean (100% regenerable)**

- [ ] Homebrew old bottles and downloads:
  ```sh
  brew cleanup --prune=all
  ```
- [ ] JavaScript package manager caches:
  ```sh
  npm cache clean --force
  pnpm store prune
  rm -rf ~/.cache/pnpm ~/Library/Caches/node-gyp
  # If using pnpm v10+, check for an obsolete legacy v3 store (e.g. ~/Library/pnpm/store/v3)
  ```
- [ ] Python caches (`uv` / `pip`):
  ```sh
  uv cache prune   # or: uv cache clean
  pip cache purge
  ```
- [ ] Superseded browser revisions inside `~/Library/Caches/ms-playwright` (keep the latest revision your tests use).

**Review before deleting**

- [ ] **Old `node_modules`** across projects and worktrees — run `npkill` from your workspace root to sort by size and last-modified date.
- [ ] Unused virtual environments (`.venv`, `venv`), Rust `target/`, or framework build outputs (`.next`, `.turbo`, `dist`).

---

### C. Containers (Docker, Colima, OrbStack)

**Safe to clean (keeps active containers & all volumes intact)**

- [ ] Inspect Docker usage first:
  ```sh
  docker system df
  ```
- [ ] Prune stopped containers, unused networks, build cache, and old unused images (do **not** pass `--volumes`):
  ```sh
  docker container prune -f
  docker network prune -f
  docker builder prune -af
  docker image prune -af --filter "until=48h"
  ```
- [ ] **Colima / Lima VM disk compaction (macOS):** pruning inside Docker only frees space inside the Linux guest filesystem. Run `fstrim` so sparse blocks are actually returned to the host SSD:
  ```sh
  colima ssh -- sudo fstrim -av
  ```
- [ ] Check for stalled Docker Desktop update downloads (`~/Library/Application Support/com.docker.install/in_progress`) and Colima download cache (`~/.cache/colima/caches`).

**Review before deleting**

- [ ] **Unattached Docker volumes** (`docker volume ls`, `docker system df -v`). Only run `docker volume prune -a` once you have verified no needed local database or fixture volume is detached.

---

### D. AI Coding Agents, Git Worktrees & Local Models

Parallel agent workflows multiply both Git checkouts and per-worktree build caches.

**Safe to clean**

- [ ] Prune dead worktree metadata across repositories:
  ```sh
  git worktree prune -v
  ```
- [ ] Remove worktrees that are **both** clean (`git status --porcelain` empty) **and** already merged into `origin/main` or `origin/develop`:
  ```sh
  # Omit --force so Git refuses to delete any worktree with uncommitted or untracked files
  git worktree remove <worktree-path>
  ```
- [ ] Remove untracked build caches (`DerivedData`, `.build`, `.next`) inside inactive worktrees.

**Review before deleting**

- [ ] **Dirty or unmerged worktrees** (e.g. under `~/.codex/worktrees`, `~/.claude-worktrees`, or project temp folders).
- [ ] **AI agent session storage** (e.g. `~/.codex`, `~/.claude`, `~/.cursor`):
  - Lower the automatic worktree retention cap in the desktop app settings if available (e.g. from 15 down to 5–8 on a 512 GB SSD).
  - Note that **archiving** a chat usually moves it on disk without freeing space (e.g. `~/.codex/archived_sessions/`). Use the tool's supported permanent deletion command (such as `codex delete --force <SESSION_UUID>`) rather than raw `rm -rf` so internal indexes stay consistent.
  - If an agent maintains a large SQLite history database (e.g. `thread_history_*.sqlite`), quit the app after deleting sessions and run `sqlite3 <db> "VACUUM;"` to shrink the file on disk.
  - Review generated media folders (e.g. `generated_images/`, screenshots, exports).
- [ ] **Local AI models** (`~/.ollama`, `~/.cache/huggingface`, LM Studio, speech-to-text model caches) — re-downloading is slow; delete only models you no longer use.

---

### E. OS Temp Files & APFS Snapshots (macOS)

If free space still looks lower than expected after deleting large files:

- [ ] Check local APFS snapshots:
  ```sh
  tmutil listlocalsnapshots /
  diskutil apfs listSnapshots /System/Volumes/Data
  ```
  - Time Machine local snapshots on the Data volume can be thinned with `tmutil thinlocalsnapshots / <bytes> 4`.
  - System snapshots named `com.apple.os.update-MSUPrepareUpdate` (alongside a large `Preboot` volume or staged files under `/System/Library/AssetsV2`) indicate a **pending macOS update** — do not try to remove them manually; installing the update and rebooting releases them and also clears `/private/tmp`.
- [ ] Avoid touching system-managed app clones under `/var/folders/.../X/` (such as browser `code_sign_clone` directories), which use APFS copy-on-write clones and can disrupt running apps.

---

## 4. Suggested maintenance cadence

- **Weekly (2 minutes):** run `disk-treemap ~ -o ~/Desktop/disk-check.html` (or `ncdu ~`), clear `DerivedData` / Docker build cache, and prune merged Git worktrees.
- **Monthly (10 minutes):** run `npkill`, review `DevCleaner.app` for old Xcode Archives/runtimes, prune old AI agent sessions + `VACUUM`, and run `colima ssh -- sudo fstrim -av` if using Colima.
