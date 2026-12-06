# Device bridge on claude-cowork-linux (Bazzite): findings

Working notes for making the claude.ai "remote-devices" bridge (get_device_info,
device_list_dir, device_request_folder_access, device_bash,
device_request_delete_permission) safe and working on this unofficial build.

- Status (2026-12-06): the laptop's install is checked out at `3784f77`
  (review fixes 1 to 3); doctor and the linked-chat checks passed there
  (2026-12-05 Pacific). Pull requests opened by Bruce on 2026-12-05:
  automount #210, sandbox #211 (johnzfitch/claude-cowork-linux).
  2026-12-06: #210 merged (`e66bb17`). John opened #214, which merges
  #211's eight commits unchanged and adds his own fd-leak fix and review
  hardening; #211 stays open and will show as merged once #214 lands.
  Next: wait for #214; then move the laptop to upstream `master`. Rollback points:
  `~/claude-desktop-rollback-phase5.txt` (`b384cb0`) and, for the pre-bridge
  build, `~/claude-desktop-rollback-bridge.txt` (`c75696b`).
- Dates: Phases 0 to 5 on 2026-12-05; review fixes on 2026-12-06.
- Shim at the start: fork commit `c75696b` (`fix/realpath-native-205`).
  Phases 0 to 3 ran on `investigate/device-bridge`, cut from `c75696b`;
  the fix lives on `fix/device-bridge`, cut from upstream `master`.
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
     has `"network": true`. With it on, the sandbox shares the laptop's
     network namespace, so it reaches the LAN (the NAS, the router) and
     every service on localhost (the local AI stack, Kokoro TTS on
     `127.0.0.1:3000`), not only the internet.
     `"readOnlyFiles": ["~/.clasprc-medical.json"]` binds named files
     read-only at the same path under the sandbox HOME.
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
- Network is all or nothing; no per-host allowlist. "All" includes the LAN
  and localhost services, not just the internet.
- The sandbox's PID 1 is bwrap. Until Phase 5 its command line named the
  folders' host paths; folders and files are now bound by fd, so it doesn't.
  `/proc/self/mountinfo` inside the sandbox still shows each bind's source
  path on its host filesystem (**confirmed by test**, 2026-12-06), so a chat
  can learn where a connected folder lives. Minor: the app already tells
  the chat the connected folders' host paths.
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

---

## Phase 5: follow-up hardening (2026-12-05)

From a review of Phase 4 (`claude/device-bridge-followup-brief.md` in the
project). Two commits on `fix/device-bridge` after `b384cb0`:
`93dda7b` (fixes 1 to 4) and `1595595` (fix 5). Rollback point is still
`b384cb0`.

### What changed

1. **Nested-folder escape (fixed).** `resolveBridgeMounts` mounted the
   `realpath` of the path the app sent without checking it was the folder
   the user granted. With delete permission on folder A and `A/sub` also
   connected, a chat could swap `sub` for a symlink and the next call
   mounted the link's target. Now the real path must equal the sent path.
   One difference is allowed: the passwd-home prefix (`/home/bazzite`)
   where the real home is `/var/home/bazzite`; below it no component may
   be a symlink. Paths outside home must have no symlink at all (so
   `mnt/nas` through Fedora Atomic's `/mnt -> var/mnt` link is refused; the
   app sends canonical paths, so that should not occur). Each folder is
   opened `O_PATH|O_NOFOLLOW`, compared through `/proc/self/fd`, and bwrap
   binds that descriptor (`--bind-fd`, `--ro-bind-fd`), so a swap between
   the check and the mount can't redirect it: in the test bwrap mounted
   the original (renamed) directory, never the link's target.
   `readOnlyFiles` had the same hole (an entry inside an `rwd` folder could
   be swapped for a link to `~/.ssh/id_*`) and get the same check.
   **confirmed by test** (cloud).
2. **In-memory filesystems capped.** `/tmp` 512 MiB, `/var/tmp` 64 MiB,
   `/sessions` (holds HOME) 512 MiB, `/dev/shm` 64 MiB, constants at the
   top of `bridge_sandbox.js`. Two more uncapped, writable tmpfs turned up
   while testing: `--dev`'s `/dev`, and the sandbox root itself (`/`,
   `/var`, `/run`, `/bridge`). Both are now remounted read-only (`/dev/null`
   and friends still work; they are device nodes). `/dev/shm` is in the
   Landlock full-rights list, so Python `multiprocessing` semaphores work
   next to an `rw` folder. Writing 600 MiB to `/tmp` fails with "No space
   left on device". **confirmed by test** (cloud).
3. **More refused folders.** The brief's list (`~/bin`, `~/.local/bin`,
   `~/.config/autostart`, `~/.config/systemd`, `~/.config/environment.d`,
   `~/.config/plasma-workspace`, `~/.local/share/applications`,
   `~/.bashrc.d`, `~/.config/fish`) plus six of the same kind:
   `~/.local/lib` (holds the npm-global Electron that launches Claude
   Desktop, and Python's user site-packages), `~/.pyenv` (shims on PATH),
   `~/.npm-global`, `~/.config/autostart-scripts`,
   `~/.local/share/systemd`, `~/.local/share/dbus-1`. Same "is, contains
   or sits inside" rule. **confirmed by test** (pure tests).
4. **Abstract Unix sockets scoped when the network is on.** With
   `"network": true` the sandbox shares the host network namespace and its
   abstract sockets. When the kernel offers Landlock ABI 6 or later, the
   helper now runs whenever the network is on and sets
   `LANDLOCK_SCOPE_ABSTRACT_UNIX_SOCKET`; without ABI 6 nothing changes
   and the trace logs one line saying the sockets aren't scoped. In the
   test, `connect()` to an abstract socket opened outside the sandbox
   fails with EPERM; with ABI 5 forced it connects (today's behaviour).
   **confirmed by test** (cloud, ABI 7). The laptop's kernel 7.3.6 should
   offer ABI 6 or later: **still a guess** until step 6.
5. **Doctor warnings.** `install.sh --doctor` warns (not fails) when a
   chunk still carries the darwin automount regex and none carries
   `cowork-automount-patched`, and when the device_bash sandbox can't run:
   the bwrap probe (`--unshare-user --disable-userns`, `--size`,
   `--ro-bind-fd`, `--remount-ro`) fails, `/usr/bin/python3` is missing,
   or `landlock` isn't in `/sys/kernel/security/lsm` (when securityfs isn't
   mounted, it asks the kernel instead). New suite `tests/test-doctor.sh`.
   **confirmed by test** (cloud).

Also: the app now probes bwrap with the real options (one folder bound by
fd) instead of the generic Cowork probe, so a bubblewrap older than 0.10.0
is refused with its own message ("Unknown option --bind-fd") rather than
failing inside the call. Only a successful probe is cached.

### Checked against

- bubblewrap: `--size` arrived in 0.7.0, `--disable-userns` in 0.8.0,
  `--bind-fd`/`--ro-bind-fd` in 0.10.0, `--remount-ro` in 0.1.2 (first
  commit containing each option, `git describe --contains` in
  github.com/containers/bubblewrap). `--size` must come right before the
  `--tmpfs` it applies to (`bwrap --help`: "only for --tmpfs"; the parser
  dies with "--size must be followed by --tmpfs"). In 0.10.0 to 0.13.1,
  `--bind-fd` checks after mounting that the mount's inode matches the
  fd's and dies with "Race condition binding dirfd" if not. **confirmed in
  code** (bubblewrap source). The laptop has 0.13.1.
- Landlock: `struct landlock_ruleset_attr` is `__u64 handled_access_fs;
  __u64 handled_access_net; __u64 scoped; …` (unpacked) and
  `LANDLOCK_SCOPE_ABSTRACT_UNIX_SOCKET` is `1ULL << 0`
  (`include/uapi/linux/landlock.h`); scopes need ABI 6
  (docs.kernel.org/userspace-api/landlock.html). The helper passes 24 bytes
  only when it scopes, 8 bytes otherwise, as before. **confirmed in code**.

### Tested in the cloud workspace

Ubuntu 24.04, bubblewrap 0.9.0 (Ubuntu's build has `--bind-fd`), kernel
6.18, Landlock ABI 7, Python 3.13; as root and as an unprivileged user.
**confirmed by test**:

| Check | Result |
| --- | --- |
| Swap `A/sub` for a link from inside the sandbox (`rwd` on A), plan again | `sub` in `failedMounts`; the link's target never mounted |
| Swap on the host between the check and the mount | bwrap mounts the original directory (renamed), not the target |
| `home/u/proj` (passwd spelling) with real home elsewhere | Mounted |
| A link as the folder, or anywhere in its path below home | Refused |
| `readOnlyFiles` entry swapped for a link to a key | Skipped, logged |
| `df` sizes of `/tmp`, `/var/tmp`, `/dev/shm`, `/sessions` | 512, 64, 64, 512 MiB |
| 600 MiB into `/tmp` | "No space left on device" |
| `touch /x`, `mkdir /var/x`, `touch /dev/x` | Read-only file system |
| `/dev/null`, `/dev/shm` | Writable |
| fds inside the sandbox | 0, 1, 2 only; none of the host's |
| fds the app process keeps after the spawn | none for the folder |
| bwrap's command line (PID 1) | no host folder paths (`/proc/self/mountinfo` still shows them; see above) |
| Abstract socket from outside, network on, ABI 7 | `connect`: EPERM (errno 1) |
| Same with ABI 5 forced | Connects (unchanged behaviour) |
| Network on + `rw` folder | Socket refused and `rm` still blocked |
| Phase 4 checks (rw/rwd/ro, git, no home, no network, env) | Unchanged, all pass |

`npm test`: 719 pass, 0 fail, 3 skipped (was 704; 15 new). Shell suites:
compat-pins 14, cowork-patch 137, doctor 28 (new), extract-swap 10,
launcher-flags 14, launcher-sync 16, pkgbuild-disclaimer 33,
install-paths stage 1: 6; all pass, as root and as an unprivileged user.

### Laptop check (step 6) — **passed on `3784f77`**

The Landlock helper from `b384cb0` onward has not run on the laptop (the
only run after it had delete permission granted, which skips the helper).
Steps for Bruce: `claude/device-bridge-laptop-check.md` in the project.
Record results here as "confirmed by test".

2026-12-05, steps 1 to 4 on the laptop: test folder
`~/claude-bridge-test-b` made, rollback point `b384cb0` saved in
`~/claude-desktop-rollback-phase5.txt`, install checked out at `fa48ed9`.
`claude-desktop --doctor`: `[OK] Automount patch: applied`, `[OK]
device_bash sandbox: bubblewrap, Landlock and python3 ready`, 21 passed,
2 warnings, 0 failed. **confirmed by test**. The app relaunched on
`fa48ed9`; the launch log still shows the known `readProcessFootprints`
warning (open item, unrelated). Still to do: the linked-chat checks
(steps 5 to 7).

2026-12-05 (Pacific), the rewritten check (review fixes), steps 1 to 5:
`~/claude-bridge-test-b/private/secret.txt` made; rollback point
`fa48ed9` saved in `~/claude-desktop-rollback-review.txt`, `git status
--untracked-files=no` clean; no `bridge.json` existed, so a new one holds
only `"refuse": ["~/claude-bridge-test-b/private"]` (step 8 removes it);
install checked out at `3784f77`. `claude-desktop --doctor`: `[OK]
Automount patch: applied`, `[OK] device_bash sandbox: bubblewrap,
Landlock and python3 ready`, 21 passed, 2 warnings, 0 failed. So the
doctor probe, which now builds a hidden folder and a hidden file, works
on bubblewrap 0.13.1. **confirmed by test**.

Step 6, same evening, app relaunched on `3784f77`, this cloud chat
linked, `claude-bridge-test-b` granted (no delete permission). Run with
`device_bash` from the chat. **confirmed by test**:

| Check | Result |
| --- | --- |
| `ls "$HOME/mnt"` | `claude-bridge-test-b` |
| Write `new.txt` | written |
| `rm new.txt` | "Permission denied"; no Python warning on stderr (Landlock helper ran) |
| Hidden `private/` | mode `d---------`; `ls`, `cat private/secret.txt`, `touch`, `rmdir`, `mv` all "Permission denied"; `secret` never shown |
| 600 MiB into `/tmp` | "No space left on device" |
| `df` | `/tmp` 512M, `/sessions` 512M, `/dev/shm` 64M, `/var/tmp` 64M |
| `touch /x` | Read-only file system |
| `pwd`, `$HOME` | `/sessions/rcw-…` |
| `/home`, `/var/home` | don't exist |
| Network | "Network is unreachable", no DNS |
| Environment | `GIT_*`, `HOME LANG LOGNAME PATH PWD SHELL SHLVL TERM TMPDIR USER` |

The chat still listed the old `~/claude-bridge-test`, deleted in an
earlier clean-up. The app noted it as not mounted and dropped it before
calling `vm.spawn` (the trace shows `failedMounts=(none)`), so the
sandbox never saw it.

Step 7, trace (home path redacted): `mounts=claude-bridge-test-b:rw+1hidden
network=off deleteGuard=landlock readOnlyFiles=(none)
failedMounts=(none)` for both calls; on the laptop,
`private/secret.txt` still reads `secret`. Step 8: the temporary
`bridge.json` removed (none existed before). **confirmed by test**.

## Review fixes (2026-12-06)

### 1. Folder names and hidden items

Found in review, **confirmed by test** in the cloud workspace before the
fix:

- A folder whose name had anything outside `[A-Za-z0-9._ -]`
  (`Photos (2024)`, `Bruce's notes`, `Données`) was refused. The app names
  mounts after the folder (chunk `Di2lG5_U`: basename, `parent--name` or
  `-2` on a clash) and only rejects `/`, `\`, NUL, `.` and `..`
  (**confirmed in code**).
- A mode with `+hide` (`rw+hide`, `rwd+hide+glob`) fell back to read-only,
  and the `hide` list was ignored, so `~/Documents` connected read-write
  came up read-only with `~/Documents/Claude` readable. The app's grammar
  (chunk `60gIKsy6`) is `ro|rw|rwd`, optionally `+hide` or `+hide+glob`,
  with `hide: [{ path, match?: "leaf-glob", prestatDepth? }]`; it adds the
  list when a connected folder contains a root it protects
  (**confirmed in code**). `prestatDepth` is ignored here; it looks like a
  VM-side lookup hint (**still a guess**).

Fix (`stubs/cowork/bridge_sandbox.js`):

- Names: any string that is one path component (no `/`, `\`, control
  characters, not `.` or `..`, at most 255 bytes).
- Modes: parsed by the app's grammar; anything else **refuses** the folder
  (was: silently read-only).
- Hide lists: each entry is checked component by component with `lstat`
  through the folder's open descriptor. Missing items are skipped; a
  symbolic link on the way is skipped and logged (inside the sandbox it can
  only point at what the sandbox already shows). A `leaf-glob` entry is
  matched case-insensitively against the folder's listing at call start.
  A malformed list, an unknown `match`, or more than 256 items refuses the
  folder.
- Covers: a hidden folder gets `--perms 0000 --size 4096 --tmpfs` then
  `--remount-ro` on top; a hidden file gets `/dev/null` bound read-only
  over it (bwrap binds are `nodev`, so opening it gives "Permission
  denied"). Both are mount points: no write, chmod, remove or rename.
- An `rwd` folder that hides something inside a subfolder runs as `rw`
  (logged), because with delete rights a chat could rename that subfolder
  and the next call would find nothing to hide. Hides at the top of the
  folder keep `rwd` (the folder root is itself a mount point).
- The startup probe and `install.sh --doctor` now include one hidden
  folder and one hidden file, so an unusable bwrap is caught before the
  first call. The doctor probe also caps `/dev/shm`, matching a real call.

bwrap options checked in its git history: `--perms` applies to `--tmpfs`
since 0.5.0, and `--perms` and `--size` may both precede one `--tmpfs`
since 0.7.0 (commit `89d64ee`); the minimum stays 0.10.0
(**confirmed in code**). Tried on bwrap 0.9.0, as root and unprivileged:
hidden folder mode `d---------`, empty for root and "Permission denied"
for a normal user; writing in it fails (EROFS for root, EACCES for a
normal user); `chmod` EROFS; `rmdir` and `mv` EBUSY. Hidden file: `cat`
"Permission denied", `rm` and `mv` EBUSY. Host copies unchanged
(**confirmed by test**).

Tests: `bridge_sandbox.test.cjs` 48 (was 39): names, modes, hide
resolution (links, globs, malformed lists, too many items, the `rwd`
drop), the plan's cover order, the probe, and end to end an `rw+hide`
folder and folder names with spaces, brackets, quotes and accents. npm
731: 728 pass, 0 fail, 3 skipped (the D-Bus portal tests); every shell
suite passes except `test-install-paths.sh` stage 2, which needs the
download site (blocked in the workspace; same result before the change).
Same results as root and as an unprivileged user. Not yet run on the
laptop.

### 2. Protected folders in three tiers, and a user "refuse" list

Found in review (**confirmed in code**): the protected list was one tier
(refuse), so harmless read-only uses of run-later folders were refused,
while several secret stores weren't on it at all (`~/.cargo`
credentials, `~/.config/git` credentials, `~/.android` adbkey, Flatpak
app data in `~/.var` including Flatpak browser profiles, Steam,
container storage and auth, `~/.claude`). The list ignored
`$XDG_CONFIG_HOME`/`$XDG_DATA_HOME`/`$XDG_STATE_HOME` and symlinked
config folders (a folder holding the real `gh` config behind a
`~/.config` link was allowed), the Homebrew prefix outside home could be
connected read-write, and there was no way to protect Bruce's own folders
(`~/dev/claude-warden`).

Fix (`stubs/cowork/bridge_sandbox.js`):

- **Never** (`NEVER_RELATIVE`): secrets, signed-in apps, Claude's and this
  layer's state, bridge.json's folder. Is, inside or contains: refused.
  "Contains" refuses rather than hides because the folders that contain
  these (`~/.config`, `~/.local`) hold secrets no list can name.
- **Hidden** (`HIDE_RELATIVE`: `~/Claude`, `~/Documents/Claude`; plus the
  user's `"refuse"`): is or inside: refused; contains: hidden with the
  covers from fix 1, even when the app sends no hide list.
- **Read-only** (`READ_ONLY_RELATIVE`, `/home/linuxbrew/.linuxbrew`):
  is, inside or contains: mounted `ro` whatever the app asked, with a
  trace line. Folders on the app's `PATH`: is or contains: `ro` (a folder
  inside a PATH folder isn't on PATH). The app's PATH comes from the
  desktop session, so shell-only additions are missed (**still a
  guess** what it holds on the laptop; the trace shows any `ro`
  downgrade).
- Every entry also counts under the XDG folders when set, and at its real
  path when a symlink is on the way.
- `bridge.json` `"refuse"`: `~/...` or absolute paths. It also wins over
  `readOnlyFiles`. A bridge.json that exists but can't be read or parsed,
  isn't an object, or has a malformed `"refuse"`, now **refuses the
  call** (was: silently used defaults, which would drop the refuse list).
  Unknown keys are logged.

Tests: `bridge_sandbox.test.cjs` 55 (was 48): the tiers end to end
(`~/bin` and a PATH folder read-only, a refused folder hidden inside a
connected `rwd` folder, deletes still working there), PATH/XDG/symlink
and Homebrew cases, bridge.json errors, the refuse list. npm 738: 735
pass, 0 fail, 3 skipped; shell suites as before. Root and unprivileged.
Not yet run on the laptop.

### 3. Docs, pull request text, doctor wording

- `install.sh --doctor`: the automount warning no longer promises that
  re-running `install.sh` fixes it (it can't when the checkout's
  `enable-cowork.py` doesn't know the build's pattern); it says to update
  the checkout if the warning stays.
- `claude/PR-device-bridge-sandbox.md`: covers fixes 1 and 2, new test
  counts, and states that `rcw-*` spawns skip `exec_capability_registry`
  and `env_filter` (the stub starts bwrap itself; **confirmed in code**,
  `_spawnBridge` in the swift stub). The two placeholders are listed at
  the top with what to put in them.
- `claude/device-bridge-laptop-check.md`: rewritten for the remaining
  linked-chat checks on the new tip, adding a hidden-item check through a
  `"refuse"` entry; `git status` ignores untracked build output.
- These notes: status header, and the `mountinfo` caveat above.

### Process memory and count: cgroup option (evaluated, not built)

`RLIMIT_NPROC` is per real user, so it either breaks the sandbox or does
nothing. A cgroup is the right tool. What it would take:

- Run bwrap as `systemd-run --user --scope --quiet --collect -p
  MemoryMax=2G -p TasksMax=512 -- bwrap …` (values are a guess to tune).
  With `--scope`, systemd-run runs the command itself, synchronously, in
  the caller's environment (systemd-run(1)), so stdout and stderr keep
  reaching the app. The whole sandbox lands in a transient scope:
  past `MemoryMax` the OOM killer acts inside the scope only, and
  `TasksMax` counts processes and threads (pids controller)
  (systemd.resource-control(5)).
- Needs the user's systemd manager with the memory and pids controllers
  delegated. Fedora's `user@.service` delegates them as far as I know:
  **still a guess**; check with
  `cat /sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/cgroup.controllers`.
- `systemd-run --user` talks to the user bus, so the spawn must pass
  `DBUS_SESSION_BUS_ADDRESS` and `XDG_RUNTIME_DIR` to systemd-run only
  (bwrap's `--clearenv` keeps them out of the sandbox).
- The folder fds (3, 4, …) must survive systemd-run into bwrap. The man
  page doesn't say; **still a guess**, needs a test.
- tmpfs pages are charged to the cgroup that wrote them (kernel cgroup-v2
  docs, not re-read for this: **still a guess**), so `MemoryMax` would
  also cover the tmpfs caps.
- Cost: one D-Bus round trip per call. Decision needed: if systemd-run
  fails, refuse the call (fail closed) or run without the cgroup and log.
- Tests: a fork bomb stops at `TasksMax`; `python3 -c
  'bytearray(3 << 30)'` is OOM-killed; the desktop session is unaffected.

Waiting for Bruce's OK before building.

### Proposal: persistent scratch home (not built)

The official app keeps a session's home between calls; ours is a tmpfs
wiped after each call, so caches, venvs and clones vanish.

Design:

- One folder per chat: `$XDG_STATE_HOME/claude-cowork/bridge-homes/<rcw-name>/`
  (parents and folder mode 0700; the name is already checked against
  `^rcw-[a-z0-9]{1,28}$`).
- Created, opened `O_PATH|O_NOFOLLOW` and bound by fd at
  `/sessions/<rcw-name>` instead of the tmpfs, full Landlock rights as now.
  `$HOME/mnt` stays a symlink created per call.
- Size: a disk folder has no tmpfs cap. Measure it before each call and
  refuse (or prune caches) above a cap, e.g. 2 GiB. Growth within one call
  is only bounded by the disk unless the cgroup work above is done
  (memory limits don't cover disk).
- Cleanup: delete homes unused for 7 days (checked at app start and on each
  spawn), and offer `claude-desktop --clean-bridge-homes`. Whether the app
  signals the end of a chat is unknown: **still a guess**.

Risks:

- Files a chat leaves behind are trusted by its next call (a planted
  `~/.gitconfig` with `core.fsmonitor`, a poisoned `~/.cache`). They stay
  inside the sandbox, so this is contained, but a prompt injected in one
  call persists to the next.
- Secrets a chat fetched (tokens, keys in `readOnlyFiles` copies) persist
  on disk in plain files under `~/.local/state`.
- Disk use grows; cleanup must be reliable.
- Two calls of one chat at once share a home (the VM has the same issue).

### Proposal: narrower `/etc` (not built)

The sandbox binds all of `/etc` read-only. It holds little that is secret
to the user account (`shadow`, NetworkManager connections and SSH host keys
are root-only), but it tells a chat a lot: LAN host names (`hosts`), NAS
mounts (`fstab`, `samba`, `nfs`), container registries, installed software.

Files tools need:

| Entry | Why | Without it |
| --- | --- | --- |
| `passwd`, `group` | user and group names | `whoami` fails; `ls -l` shows numbers |
| `nsswitch.conf` | name-service order | glibc defaults; usually fine |
| `hosts`, `resolv.conf` (+ its `/run` target), `host.conf`, `gai.conf` | name resolution | `getent hosts localhost` fails; DNS fails with network on |
| `ssl`, `pki`, `ca-certificates`, `crypto-policies` | TLS trust and Fedora's OpenSSL policy | Python `ssl` has no CA certificates; HTTPS fails |
| `ld.so.cache`, `ld.so.conf`, `ld.so.conf.d` | library lookup | slower startup; libraries in extra paths not found |
| `alternatives` | `/usr/bin/*` links managed by alternatives | those commands vanish (on Ubuntu, `python3` itself) |
| `localtime` | time zone | times shown in UTC |
| `services`, `protocols` | port and protocol names | `getservbyname("https")` fails |
| `gitconfig`, `mime.types`, `os-release` | system git config, MIME guessing, distro checks | minor |

The "Without it" column is reasoning (**still a guess**) except for the
rows the workspace test below covers.

Tried in the cloud workspace (Ubuntu): with only these bound, `whoami`,
`ls -l`, Python `ssl`, `git commit`, `getent`, `getservbyname`, `curl` and
`openssl` behave as with the full `/etc`; with an empty `/etc`, `whoami`,
`ls -l` names, `getent`, Python (via alternatives) and `ssl` break.
**confirmed by test** there; Fedora's list (`pki/ca-trust`,
`crypto-policies`) is **still a guess** until tried on the laptop.
Risk: an unlisted tool breaks in a confusing way; an opt-in
(`"fullEtc": true` in `bridge.json`) would be the escape hatch.

### Open (out of scope, unchanged)

- Cowork sessions and VM-placed plugin MCP servers still run on the host
  unless `CLAUDE_COWORK_SANDBOX=1`.
- `vm.readFile` / `vm.writeFile` pass non-`/sessions/` paths straight to
  the host filesystem (side finding above).
- The `readProcessFootprints` warning in the launch log.
- Files a chat writes into a connected folder (`package.json` scripts,
  `.git/hooks`, a `Makefile`, `.envrc`) run unsandboxed when Bruce runs
  them later. Same on the official app. Documented in the FAQ entry.
- The refused-folder list is a denylist and can't be complete (editor
  configs, `~/.config/git`, and so on). The FAQ says to connect project
  folders, not configuration folders.
- The bridge finds `bwrap` on `/usr/bin:/bin` only, so on NixOS it is
  refused (it never worked there).
- A refused delete says "Permission denied", not "Operation not
  permitted".
- Paths with a symbolic link below the home prefix are refused even when
  the link is harmless (a symlinked `~/.config`, links made by a dotfile
  manager). Connect the real path instead.

### Pull request branches (step 7)

No upstream pull request had been opened from `pr/device-bridge-sandbox`
(upstream's `refs/pull/*` heads end at #208; none points at `f27bbb7` or
`b539a91`), so the split rebuilds it:

- `pr/automount-5x` (`b539a91`, pushed): only the `enable-cowork.py` fix,
  on upstream `master` `ae981e2`. npm 680 pass; cowork-patch 137.
- `pr/device-bridge-sandbox-v2` (`d47609c`, pushed): upstream `master` +
  the sandbox commit (`f27bbb7` cherry-picked, its FAQ entry included) +
  the Phase 5 code, doctor and FAQ commits. Same tree as
  `fix/device-bridge` minus `BRIDGE_NOTES.md` and the automount fix. npm
  719 pass as root and unprivileged; all shell suites pass; the two PR
  branches merge cleanly.
- `pr/device-bridge-sandbox` (`f27bbb7`) is unchanged: replacing it with
  `-v2` is the one force-push. Opening the pull request from `-v2`
  instead needs no force-push.
- 2026-12-05: Bruce will push and open the pull requests himself, later.
  Nothing force-pushed; no pull request opened yet.
- 2026-12-06: review fixes 1 to 3 added to `pr/device-bridge-sandbox-v2`
  as three new commits (`5f379cc`, `2ffb40e`, `0d36ba3`; tip `0d36ba3`,
  fast-forward, no force-push). npm 738: 735 pass, 0 fail, 3 skipped;
  cowork-patch 132 (no automount fixture on this branch), doctor 30, other
  suites as before; root and unprivileged. It still merges cleanly with
  `pr/automount-5x`, and the merge equals `fix/device-bridge` minus
  `BRIDGE_NOTES.md`.

Descriptions: `claude/PR-device-bridge-sandbox.md` and
`claude/PR-automount-5x.md` in the project.

2026-12-05 (Pacific): Bruce opened both upstream, from the fork, with
"Allow edits by maintainers" on:

- #210 `fix(enable-cowork): match the 5.x automount alternation
  (net|home|network)`, from `pr/automount-5x` (`b539a91`, 1 commit,
  2 files).
- #211 `feat(bridge): sandbox device_bash from linked claude.ai chats like
  the Cowork VM`, from `pr/device-bridge-sandbox-v2` (`0d36ba3`, 8
  commits, 10 files); its body links #210.

Pushing to either branch now updates its pull request; change them only
on purpose. `pr/device-bridge-sandbox` (`f27bbb7`) is unused; delete it
once #211 is settled.

2026-12-06: #211's CI failed one test: the runner leaves fds 142 and 145
open without close-on-exec, bwrap passed them on, and they showed up in
the sandbox (`0 1 142 145 2 3`). A real gap: any descriptor Claude
Desktop inherits that way reaches the chat's shell. **confirmed by test**
(reproduced with `exec 142</dev/null 145</dev/null` before `node --test`).
I wrote a fix that closes them inside the sandbox before the command; it
was not pushed (Bruce hadn't okayed a push to the open pull request) and
is parked on local branches only. John fixed it in #214 instead
(`c6536a6`: bash closes every descriptor above stdio and the folder fds
before exec'ing bwrap, with a test that plants fds 150/151). So nothing
more is pushed to `pr/device-bridge-sandbox-v2`: keeping its head at
`0d36ba3` lets GitHub mark #211 merged when #214 lands.

- #210 merged into upstream `master` on 2026-12-06 (`e66bb17`), followed
  by John's #213 (`e98161e`, reports dropped automount roots and warns on
  a new one).
- #214 (John, open): `feat(bridge): sandbox device_bash from linked chats
  (#211) with the fd-leak fix`, head `f4a8380`; on top of #211: the fd
  fix, a custom install folder protected, refuse wins over the outputs
  exception, more protected places, never mount the install folder,
  Landlock ABI 2 required. Copilot's review lists issues; later commits
  address several (not yet checked one by one).
- The laptop (`fix/device-bridge`, code at `3784f77`) doesn't have the fd
  fix. Whether Claude Desktop inherits such descriptors there is
  unknown. The laptop stays on `fix/device-bridge` until both
merge, then moves back to upstream `master`. Likely review point:
CONTRIBUTING calls `exec_capability_registry` "the only exec admission
point", and `rcw-*` spawns start bwrap outside it (said in #211's
security section).
