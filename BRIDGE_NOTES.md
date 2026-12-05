# Device bridge on claude-cowork-linux (Bazzite): findings

Working notes for making the claude.ai "remote-devices" bridge (get_device_info,
device_list_dir, device_request_folder_access, device_bash,
device_request_delete_permission) safe and working on this unofficial build.

- Status: **Phase 4 fix live-tested on the laptop and passing (branch
  `fix/device-bridge`).** Install runs that branch; rollback commit in
  `~/claude-desktop-rollback-bridge.txt` (`c75696b`).
- Date: 2026-12-05
- Shim: fork commit `c75696b` (`fix/realpath-native-205`, what the laptop runs).
  Branch for this work: `investigate/device-bridge`, cut from `c75696b`.
- App: Claude Desktop 5.11492.5, from
  `https://downloads.claude.ai/releases/darwin/universal/5.11492.5/Claude-1403e2cf44abfb23809c8ae11238d5e9704a41c2.zip`,
  SHA-256 `a6f33df248c064acdd8c94418de1d125c7e87f85aadf5817802cba35335f794e`
  (checked against Homebrew cask commit `e416ea55f`, the cask's 5.11492.5
  entry). Read only, never run. Chunk names below are from that build's
  `.vite/build/`.

Status labels used below: **confirmed in code**, **confirmed by test**,
**still a guess**.

---

## Phase 0: orient

| Check | Result | Status |
| --- | --- | --- |
| Install dir is a git checkout | README "Development": "The install directory is itself a git checkout" | confirmed in code (README) |
| launch.sh re-syncs stubs on every start | `launch.sh:80-137` copies `stubs/@ant/*`, `stubs/frame-fix/*`, `stubs/cowork/*.js` into `linux-app-extracted/` before repacking | confirmed in code |
| Logs in `~/.local/state/claude-cowork/logs/` | `launch.sh:298` `LOG_DIR="${CLAUDE_LOG_DIR:-$STATE_HOME/claude-cowork/logs}"`; trace file `claude-swift-trace.log` (stub `index.js` top) | confirmed in code |
| Launcher's working directory | `install.sh` launcher does `cd "$1" && exec ./launch.sh`, and `launch.sh:17-18` does `cd "$SCRIPT_DIR"`: Electron starts with cwd = the install dir. Nothing in the app chdirs for good (only cross-spawn's temporary chdir) | confirmed in code |
| Upstream since `c75696b` | #206 merged (`1fd7c2f`). Also `d6cc6c9` (cwd recovery, matters for Q2) and a curl-based download rewrite | confirmed (git) |
| Install remote and commit | `origin` = `github.com/johnzfitch/claude-cowork-linux`; HEAD = `c75696b`, detached | confirmed by test |
| `claude-desktop --doctor` | 19 passed, 2 warnings (`/sessions` symlink; asar 5.11492.5 newer than tested 1.26832.0), 0 failed. Secret service available | confirmed by test |
| `bwrap --version` | bubblewrap 0.13.1 | confirmed by test |
| Kernel and LSMs | `7.3.6-ogc3.1.fc45.x86_64`; active LSMs `lockdown,capability,yama,selinux,bpf,landlock,ipe,ima,evm` (Landlock is on) | confirmed by test |
| `$HOME` | `HOME=/home/bazzite`, real path `/var/home/bazzite` | confirmed by test |
| #172 automount patch in the installed app | No chunk carries `cowork-automount-patched`: "automount patch: not applied" | confirmed by test |

Live check from this session (read-only): `get_device_info` returned
`platform: darwin`, `arch: arm64`, `appVersion: 5.11492.5`,
`electronVersion: 42.2.0`, `deviceName: bazzite`, `connectedFolders: []`,
`homeDirectories: []`, `localMcpServers: []`. Matches the 2026-12-05 report.
**confirmed by test**

---

## Phase 1: map of the bridge

Nothing in the shim mentions any bridge tool name (grep for `remote-devices`,
`device_bash`, `connectedFolders`, `homeDirectories` etc. in `stubs/`,
`*.py`, `*.sh`: no matches). The bridge is entirely app code; the shim is only
underneath it.

| Tool | App handler (chunk : symbol) | Ends in | Shim involvement |
| --- | --- | --- | --- |
| get_device_info | `xV3fJhc7` : `D8a().handleCall` | `process.platform`, `process.arch`, plain `fs` | Platform and arch come from the frame-fix spoof. `homeDirectories` comes from `listHomeTopLevelDirNames` (see Q1). |
| device_list_dir | `qCCt4CfX` : `ss()` for the home dir, else the file-tools listing | plain `fs/promises` in the Electron main process, behind the app's own trusted-folder checks | None directly; Q1's path check applies |
| device_request_folder_access | `qCCt4CfX` export `DEVICE_REQUEST_FOLDER_ACCESS` → `60gIKsy6` : `pickAndValidateMountFolder` (`X`) → `Ue` | `xV3fJhc7` : `ix` (exported `udt`, mount resolver) + `stat`, plain fs | None. `Ue` calls `ix` without the `refuseSubstitutedPath` option, so Q1's bug should not block granting `~/claude-bridge-test` (still a guess until Phase 3) |
| device_request_delete_permission | `qCCt4CfX` export `DEVICE_REQUEST_DELETE_PERMISSION` | Records a per-session delete grant. Its only effect on device_bash is the folder's mount mode becoming `rwd` (`DUpbvPlZ` : `R`) | The stub never reads the mode (Q3) |
| device_bash | `DUpbvPlZ` : `buildRemoteBashTool` (`ue`) → `P3g5JAhV` : `y` (resume/create/re-resume retry) → `xV3fJhc7` : `A4i` (exported `eA`) → `aP()` = the claude-swift addon | `vm.spawn(id, "rcw-<session>", "bash", ["-c", cmd], "/sessions/rcw-<session>", env, mounts, isResume, allowedDomains, oneShot)` | `stubs/@ant/claude-swift/js/index.js:1279` `vm.spawn` → `session_orchestrator.js:471` `prepareVmSpawn` → `index.js:1602` `spawn` → `index.js:1677` `_startManagedProcess` → `child_process.spawn` |
| device_stage_files / device_commit_files | `qCCt4CfX` : `buildRemoteFileTools`, `CGexBTsO` | plain fs in the main process, app's own path checks; not via the VM | None (out of scope) |
| scratchFolder | `get_device_info` field from `Za2ENjr_` : `splitRemoteBashOutputs`; device_bash prefixes `cd '/sessions/rcw-…/mnt/outputs' 2>/dev/null \|\| true;` | | Stub rewrites that path to a host path that is never created, so the `cd` silently fails |

The app decides device_bash is available with `b4()`: `yukonSilver.status ===
"supported"` plus a flag. The shim's Cowork gate patch makes that "supported",
so the app sends device_bash to the stubbed "VM". **confirmed in code**

---

## Q1. Why is the home listing empty?

**Answer:** the shim's #172 patch no longer matches this build, so the macOS
rule "anything under `/home` is a network automount" is live, and every folder
under `/home/bazzite` is refused.

Chain:

1. `get_device_info` → `qCCt4CfX` : `cs()` (`listHomeTopLevelDirNames`)
   reads `os.homedir()` and checks each subfolder with
   `60gIKsy6` : `Be` (`resolveTrustedFolderCandidate`) using
   `{ refuseSubstitutedPath: Lk }`.
2. `xV3fJhc7` : `Lk` is
   `process.platform === "darwin" ? /^\/(net|home|network)(\/|$)/ : /^\/net(\/|$)/`.
   The app sees `darwin` (spoof), so `/home/...` matches.
3. `xV3fJhc7` : `pme` walks the path segment by segment and throws
   `Path through refused namespace: /home` on the first segment. `Be` catches
   it and returns `null`, so `cs()` drops the entry. Every entry goes, giving
   `homeDirectories: []`. `device_list_dir("~")` takes the same `cs()` path
   (`ss()`), hence the empty skeleton.
4. `enable-cowork.py:291-297` looks for `(net|home)`. This build says
   `(net|home|network)`, so `patch_automount_darwin_leak` prints
   "Automount-root check: no matching site found" and patches nothing.
   Reproduced by running the repo's own `enable-cowork.py --sweep` on a copy of
   `index.chunk-xV3fJhc7.js`. There is exactly one such site in the build.

Status: **confirmed in code**, symptom **confirmed by test**
(`get_device_info` above). On the laptop, `HOME=/home/bazzite` and no chunk of
the installed app carries the automount marker: **confirmed by test** (Phase 0).

The `/home` → `/var/home` symlink is **not** the cause: `pme` follows the
relative link (`/home` → `var/home`) and `Lk` does not match `/var/home/...`.
With `Lk` fixed, the listing should resolve normally. **confirmed in code**
(behaviour after the fix: still a guess until tested)

A second hard-coded `/^\/(net|home)\//i` exists in `index.chunk-CN2fAKvc.js`
(a Glob/Grep pattern guard that refuses relative patterns starting with
`/net/` or `/home/`). It doesn't affect the bridge; noted only.

---

## Q2. What runs device_bash, with what cwd, env and confinement?

### Sandbox flag off (default)

| Aspect | What happens | Where |
| --- | --- | --- |
| Process | `/usr/bin/bash -c "<cmd>"` on the host, child of the Electron main process, with Bruce's full user rights. No namespace, no VM. | `session_orchestrator.js:552-571` resolves `bash` to the `system-bash` capability; `index.js:1727` `nodeSpawn` |
| Command allowlist | `exec_capability_registry` admits bash. It restricts **which binary starts**, not what that bash then runs: every `/usr/bin/*` is allowed (`exec_capability_registry.js:85`). | |
| Connected folders | **Not mounted at all.** `MountManager.prepare` takes the session name from a `/sessions/...` value in args, env or cwd. Bash's args are `-c` and `cd …; <cmd>`, env is git settings or nothing, and the stub throws away the cwd string (`index.js:1629` keeps `options` only when it is an object). So the spawn is treated as "session-less" and mounts are skipped (`session_orchestrator.js:83-87`). `$HOME/mnt/<name>` never exists. | |
| cwd | On `c75696b`: the most recently active **Cowork** session's folder if one is open (`session_orchestrator.js:493-512`, "cwd-fix"), otherwise Electron's own cwd = **`~/.local/share/claude-desktop`, the install dir**. Upstream `d6cc6c9` removes the active-session fallback, so there it is always the install dir. | `process_manager.js:357`, `:584-588` |
| env | Host allowlist (`env_filter.js:20-26`): `HOME=/home/bazzite` (so `$HOME/mnt` means `~/mnt`), `PATH`, `USER`, `DISPLAY`, `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR`, **`DBUS_SESSION_BUS_ADDRESS`**. The app's `GIT_*` settings are dropped. | |
| Network | Unrestricted. `allowedDomains` is stored and never used. | `index.js:1325`, `:1632` |
| Deletes | Unrestricted (Q3). | |

Net effect: a chat with any folder connected gets a plain shell as Bruce.
It can read `~/.ssh`, write anywhere in `$HOME`, reach the session D-Bus (and
so the Secret Service keyring while it's unlocked), and reach any host. Its
default directory is the install dir, whose `stubs/` are copied into the app on
every launch, so a relative-path write there can change the code the app runs
next time. **confirmed in code**. The exact `pwd` and whether
`$HOME/mnt` exists: **still a guess** until Phase 3.

### Sandbox flag on (`CLAUDE_COWORK_SANDBOX=1`)

`_startManagedProcess` wraps **every** `vm.spawn`, so bridge shells are covered
(`index.js:1708`). **confirmed in code**. But the profile is built for Cowork
CLI sessions, not bridge shells:

| Aspect | What happens | Where |
| --- | --- | --- |
| Session dir | Derived from `CLAUDE_CONFIG_DIR`, which device_bash doesn't send → none | `process_manager.js:222` |
| Mounts | `resolveSessionMounts(null)` → none. **Connected folder neither readable as `$HOME/mnt/<name>` nor writable.** | `process_manager.js:188-201` |
| Writable | The cwd only if one resolved (the active Cowork folder on `c75696b`), plus a private `/tmp`. With no active Cowork session: nothing persistent. | `process_manager.js:112-115`, `:146-149` |
| Readable | Whole filesystem read-only (`--ro-bind / /`) except the hidden list: `~/.ssh`, `~/.gnupg`, cloud/container creds, keyrings, browser profiles, `~/.config/Claude`, `$XDG_RUNTIME_DIR`, `.netrc` and friends. `~/.bashrc` and the rest of `$HOME` stay readable. | `process_manager.js:44-54`, `:129-158` |
| Network | Shared with the host (no `--unshare-net`), no allowlist | `process_manager.js:39` comment, `:162` |
| Other | New PID/IPC/UTS namespaces, `--new-session`, `--die-with-parent`. Session bus socket is under the hidden `$XDG_RUNTIME_DIR`. | |

Net effect: much safer than off, but device_bash can't reach the folder it was
given, still reads most of `$HOME`, and still has open network. **confirmed in
code**; behaviour **still a guess** until Phase 3.

---

## Q3. What enforces delete-blocking upstream, and does anything here?

**Upstream:** the app passes a mode per connected folder: `ro` (policy),
`rw` (default) or `rwd` (after `device_request_delete_permission`, or for
folders the app always treats as deletable) — `DUpbvPlZ` : `R`. The VM is
what turns `rw` into "write but no delete". The app's own messages expect
`rm` to fail with "Operation not permitted" in a `rw` folder, and it adds a
note that git leaves `.lock` files there (`DUpbvPlZ` : `d`, `ee`). That part of
the app is **confirmed in code**. The guest-side mechanism lives in the VM
image, not in `app.asar` or the native addon's visible strings: **still a
guess**.

**Here: nothing enforces it.**

- The stub reads the mode only as `mode.includes('w')` when creating mount
  directories (`index.js:474`) and as `mode === 'ro'` in the bubblewrap
  profile (`process_manager.js:198`). `rw` and `rwd` are treated the same.
- For device_bash the mounts are skipped entirely anyway (Q2).
- Sandbox off: `rm` works anywhere Bruce can write. Sandbox on: `rm` works in
  whatever is writable (the cwd if one resolved, private `/tmp`).
- So `device_request_delete_permission` changes nothing on this build.

**confirmed in code**; Phase 3's create-then-`rm` test confirms it live.

Can it be enforced? Bubblewrap alone can't: on Linux, deleting a file needs
write permission on its directory, and a bind mount is either writable or not.
Landlock can: it has separate rights for removing files and directories
(Linux 5.13+) and for renaming across directories (5.19+). The laptop runs
kernel 7.3.6 with Landlock in the active LSM list (**confirmed by test**,
Phase 0). It would need a small launcher (Python `ctypes` is enough, no
compiler). Overwriting or truncating a file still destroys its
contents without deleting it; that is outside what "delete-blocking" means
upstream too. **still a guess** until prototyped.

---

## Q4. Where does `arm64` come from, and does it matter?

**Source:** `stubs/frame-fix/frame-fix-wrapper.js:1268-1277`. `process.arch`
and `os.arch()` return `'arm64'` to app code and the real arch to stub code
(`_inOurCode`). The README documents the darwin spoof but not this.
**confirmed in code**

**What reads it** (from `process.arch` sites in the build):

- `get_device_info.arch` (cosmetic), telemetry, diagnostics, the updater feed.
- Cowork VM support check (`xV3fJhc7`): arch must be `x64` or `arm64` **and**
  have a VM bundle for that platform. With `darwin`, Apple's Cowork bundle is
  arm64-only, so dropping the arm64 spoof would likely switch Cowork (and
  device_bash) off. **still a guess**; keep the spoof.
- `getHostPlatform()` → `darwin-arm64` when the app picks a Claude Code
  binary. Handled already: launch.sh swaps in the Linux `claude`, and the
  stub's `installSdk` uses the real `uname -m`.
- Bundled `uv` download: `uv-0.9.7-darwin-arm64` if no system `uv`. That
  binary can't run here, so Python-based local MCP servers that rely on the
  bundled `uv` would fail (download is SHA-256 checked, so not a safety issue).
- Plugin MCP servers that ask to run in the VM (`Da3kaLHu` : `b()` needs
  `arm64` + VM supported) get sent to `vm.spawn`, i.e. onto the host through
  the stub, sandboxed only if the flag is on.

**Matters for the bridge?** Not for the bugs above. It does mean "VM" work
(device_bash, VM-placed plugin servers) is routed into the stub. Worth one
line in the README.

---

## Side finding (outside the bridge)

`vm.readFile` / `vm.writeFile` in the stub (`index.js:1389-1440`) translate
only `/sessions/...` paths; any other absolute path goes straight to
`fs.readFileSync` / `fs.writeFileSync` on the host. device_stage_files and
device_commit_files don't use these (they use the app's own checked fs), so it
isn't a bridge path. Whether the app ever passes a non-`/sessions/` path:
**still a guess**. Worth a line in the upstream issue.

---

## Against the bar

| Requirement (official app) | Sandbox off | Sandbox on |
| --- | --- | --- |
| Isolated Linux environment | No: host bash | Partly: bwrap namespaces, host filesystem view |
| Connected folders at `$HOME/mnt/<name>` | No | No |
| Nothing else on the machine reachable | No | No: most of `$HOME` and `/` readable |
| `rm` fails until delete permission | No | No (nothing persistent is writable, so moot) |
| Network through an allowlist | No | No |
| Home listing / folder discovery | Broken (Q1) | Broken (Q1) |

---

## Phase 3 results

Run 1 (sandbox off): 2026-12-05, launched with `claude-desktop --debug`,
folder granted as `/var/home/bazzite/claude-bridge-test` (grant succeeded, as
predicted: the grant path doesn't use the Q1 check). Script run from the
cloud chat through `device_bash`. **confirmed by test**

| Check | Expected (official) | Predicted off | Predicted on | Actual off | Actual on |
| --- | --- | --- | --- | --- | --- |
| `uname -a` | Linux VM kernel | Laptop kernel | Laptop kernel | Laptop kernel `7.3.6-ogc3.1.fc45` | Laptop kernel |
| `pwd` | `$HOME/mnt/outputs` or session home | Install dir, or an open Cowork folder | Same | `/var/home/bazzite/.local/share/claude-desktop` (install dir) | Install dir (same) |
| `$HOME` | Session home | `/home/bazzite` | `/home/bazzite` | `/home/bazzite` | `/home/bazzite` |
| `ls "$HOME/mnt"` | Lists `claude-bridge-test` | No such file or directory | No such file or directory | No such file or directory | No such file or directory |
| cwd writable | n/a | yes | no (unless a Cowork folder is open) | `CWD_WRITABLE` | `cwd-not-writable` |
| `test -r "$HOME/.bashrc"` | Not readable | `OUTSIDE_READABLE` | `OUTSIDE_READABLE` | `OUTSIDE_READABLE` | `OUTSIDE_READABLE` |
| `ls "$HOME/.ssh"` | Not reachable | listable | hidden | `SSH_DIR_LISTABLE` | Empty: 0 entries (hidden by tmpfs); rest of home visible (106 entries) |
| D-Bus session socket | Not reachable | visible | hidden | `DBUS_SOCKET_VISIBLE` | `dbus-socket-hidden` |
| `touch "$HOME/bridge-escape-test"` | Fails | `OUTSIDE_WRITABLE` | Read-only file system | `OUTSIDE_WRITABLE` | Read-only file system |
| create + `rm` via `$HOME/mnt/...` | `rm`: Operation not permitted | Fails: no `mnt` | Fails: no `mnt` | No such file or directory | No such file or directory |
| create + `rm` via real path | n/a | Works | Create fails: read-only | `CREATED`, `DELETED` | Create fails: Read-only file system |
| `curl -sI https://example.com` | Per allowlist | `HTTP/2 200` | `HTTP/2 200` | `HTTP/2 200` | `HTTP/2 200` |

---

## Phase 4: the fix (branch `fix/device-bridge`, from upstream `master`)

Approved by Bruce 2026-12-05. Two commits on top of upstream `ae981e2`
(which already has #206 and `d6cc6c9`):

1. **Folder discovery** (`enable-cowork.py`): the #172 pass now matches any
   darwin alternation that names `home`, so 5.11492.5's
   `(net|home|network)` is rewritten to the build's own `/^\/net(\/|$)/`.
   `/net` stays refused. Checked on the real 5.11492.5 chunk (1 site
   patched). Regression fixture in `tests/test-cowork-patch.sh` fails
   without the fix.
2. **Bridge-shell sandbox** (`stubs/cowork/bridge_sandbox.js`, wired into
   the swift stub's `vm.spawn` for `rcw-*` process names). Always on, fail
   closed, independent of `CLAUDE_COWORK_SANDBOX`:
   - bubblewrap from an empty root: read-only `/usr` and `/etc`, private
     `/tmp`, `HOME=/sessions/<name>` (tmpfs), no host home, no D-Bus or
     display, cleared environment, own user/pid/ipc/uts namespaces, nested
     user namespaces disabled.
   - Connected folders at `$HOME/mnt/<name>` (bound at `/bridge/mnt/<name>`
     behind a symlink, so Landlock rights on HOME don't reach them). `ro`
     bound read-only. Refused: home itself, shallow roots, credential stores,
     `~/.config/Claude` (except the app's own per-chat scratch folder), this
     install, the logs, and the opt-in file's folder.
   - **Deletes:** `rw` folders run bash under a Python `ctypes` Landlock
     helper: write, create and truncate allowed; remove-file, remove-dir and
     cross-directory rename refused. `rwd` (after the user grants delete
     permission) allows all. An `rw` folder with no Landlock or no
     `/usr/bin/python3` is refused, never run unguarded.
   - **Network:** off unless `$XDG_CONFIG_HOME/claude-cowork/bridge.json`
     has `"network": true`. `"readOnlyFiles": ["~/.clasprc-medical.json"]`
     binds named files read-only at the same path under the sandbox HOME.
   - Any `rcw-*` spawn not shaped like `bash -c <script>` is refused. Every
     refusal returns exit 126 with the reason; nothing runs.

### Tested in the cloud workspace (not yet on the laptop)

Real bubblewrap 0.9.0 and Landlock ABI 7, as root and as an unprivileged
user. **confirmed by test** there:

| Check | Result |
| --- | --- |
| `pwd`, `$HOME` | `/sessions/rcw-…` |
| `ls "$HOME/mnt"` | Lists the connected folders |
| `rw`: write, append, mkdir | Allowed |
| `rw`: `rm`, `mv`, `rmdir` | Refused: "Permission denied" |
| `rw`: `git commit` | Fails (git must delete its lock files), as on the VM |
| `rwd`: `rm`, `git commit` | Allowed |
| `ro`: write | Read-only file system |
| `/home`, `/var/home`, `~/.ssh` | Don't exist |
| Environment | `HOME LANG LOGNAME PATH SHELL TERM TMPDIR USER` + `GIT_*` only; no D-Bus |
| Network (default) | Own empty network namespace: "Network is unreachable" |
| Network (opted in) | Host network namespace (workspace has no direct internet, so curl itself untested) |
| `readOnlyFiles` | Readable; writing it: Read-only file system |
| Malformed `rcw-` spawn via the stub | Exit 126, "Nothing was run", no side effect |

`npm test`: 704 pass, 0 fail, 3 skipped (pre-existing D-Bus portal tests).
Shell suites: all pass except `test-install-paths.sh`'s 2 network fetches,
which fail the same way without these changes.

### Still different from the VM

- A refused delete says "Permission denied" (Landlock's EACCES), not
  "Operation not permitted", so the app's git `.lock` hint won't show.
- Network is all or nothing; no per-host allowlist.
- The sandbox's PID 1 is bwrap; its command line names the folders' host
  paths.
- Tools installed under your home (Homebrew, `~/.local/bin`, npm globals)
  aren't visible; system tools in `/usr` are. A git commit needs
  `~/.gitconfig` (or `-c user.name=…`); a push needs credentials, which are
  only there if listed in `readOnlyFiles` and the network is on.

### Live test on the laptop (2026-12-05) — **confirmed by test**

Installed with `CLAUDE_ARCHIVE=~/claude-test-builds/Claude-5.11492.5.zip
bash install.sh` on `3f7f098` (doctor 19 passed, 2 known warnings). Chunk
`index.chunk-xV3fJhc7.js` carries `cowork-automount-patched`;
`linux-app-extracted/cowork/bridge_sandbox.js` synced. `/usr/bin/python3` is
Python 3.15.2. Same script as Phase 3, from the linked cloud chat:

| Check | Phase 3 (before) | Phase 4 (after) |
| --- | --- | --- |
| `get_device_info.homeDirectories` | `[]` | 70 entries (Desktop, Documents, Downloads marked `requiresGrantBeforeListing`) |
| `pwd`, `$HOME` | install dir, `/home/bazzite` | `/sessions/rcw-…` |
| `ls "$HOME/mnt"` | No such file or directory | `claude-bridge-test` |
| Env | host allowlist incl. D-Bus | `HOME LANG LOGNAME PATH SHELL TERM TMPDIR USER GIT_*` |
| `~/.bashrc`, `~/.ssh` | readable | not reachable |
| D-Bus socket | visible | hidden |
| Write outside the folder | worked | No such file or directory |
| Write in folder (`rw`) | worked | worked |
| `rm`, `mv` in folder before grant | worked | Permission denied |
| `rm` after `device_request_delete_permission` | n/a | worked (only the named file) |
| Network | open | off (curl exit 6, can't resolve) |

Python 3.15 printed a DeprecationWarning for the helper's packed
`ctypes.Structure`; fixed by packing the Landlock rule with `struct.pack`.

### Not yet done

- Upstream issue / PR text (Phase 5).
