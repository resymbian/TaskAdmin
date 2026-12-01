# TaskAdmin

A small S60 3rd Edition task manager for the Nokia E51 (RM-244 / S60 3rd FP1),
built with the same native toolchain as NotiHelper.

It lists the phone's running tasks from the window server and lets the Options
menu close one, kill the process that owns it, or mark every message in the
local message store as read.

## Install

1. `TaskAdmin.sisx` is self-signed and requests `PowerMgmt`, `ReadUserData`
   and `WriteUserData`.
2. On a normal phone the installer refuses `PowerMgmt` (`CapabilitiesCannotBe
   Granted`). Install through a patched `installserver` / Open4All, or install
   `TaskAdmin.exe` directly into `C:\sys\bin` and grant the capabilities with
   your developer certificate. The virtual E51 used for development already
   has the patched installserver in `C:\sys\bin`.
3. Install `TaskAdmin.sisx`. UID3 is `0xA0000D16`, so it is a separate app from
   NotiHelper (`0xA0000D15`).
4. Open **Task Admin** from the application menu.

## Menu

The interface is in English.

| Command | Effect |
| --- | --- |
| Refresh | Rereads the window groups without closing the app. |
| Close task | `TApaTask::EndTask()` - polite close, try this first. |
| Kill task | `TApaTask::KillTask()` - asks the window server to terminate the process that owns the task. |
| Mark all read | Walks the message store and clears the unread flag of every message. The app closes itself afterwards. |
| Exit | Closes TaskAdmin (also the right soft key). |

Each row names the task and, in brackets, the process that owns it. A window
group without a caption is labelled by its process instead of `Task 17`: the
S60 Java runtime appears as `Java: j9mm` (or whichever JVM process the ROM
uses), protected system servers as `System: ...`, and any other captionless
process by its executable name. That makes it obvious which row is a Java MIDlet
host and which is a native service.

`Kill task` ends the whole process, so it also closes every other window
group that process owns. In particular, **all Java MIDlets share one runtime
process**: killing Discofi, ResyGram or NotiHelper this way closes all of them.
Use `Close task` when you only want to leave one MIDlet.

There used to be a separate "kill processes" entry that killed every process
with the executable name. It was removed: `TApaTask::KillTask` already ends the
owning process, and the extra code path made Avkon's FEP dereference NULL
(`KERN-EXEC 3`) while the focus returned. The window-server path is the stable
one on this ROM.

A short protected-process list (`SysAp`, `EikSrv`, `WsSrvr`, `AppArf`, `EApps`,
`StartContent`, kernel/file/socket servers, ...) prevents the menu from killing
the phone itself. Anything else is fair game, including system applications;
close those only if you know how to reboot.

## Mark all read

`Mark all read` opens a `CMsvSession`, walks the global Inbox first (the one
the standby screen counts) and then the whole message-store tree. It only
touches entries of type `KUidMsvMessageEntry` with the unread flag set, so
folders and service entries are left alone. Errors on individual messages are
ignored so one locked message cannot abort the walk.

The operation runs a nested scheduler inside the key handler. Keeping the UI
alive afterwards makes the Avkon FEP dereference NULL on this ROM, so the
command commits the changes, writes the log line and exits the app cleanly.
The standby unread counter drops immediately; reopen Task Admin to continue.

## Log

Every action is appended to `C:\Data\TaskAdmin.log`:

```
construct
powermgmt=yes
tasks=14
refresh ok
container ready
action=16387 wg=27 pid=334 name=NotiHelper
killed task
tasks=12
marked read=3 inbox=3
```

`action=...` uses the command id, then the window-group id, PID and caption.
`killed task` means `TApaTask::KillTask` was issued; `marked read=N inbox=M`
reports messages changed in total and in the global Inbox.

## Build

With the Nokia S60 3rd FP1 SDK:

```sh
EPOCROOT=/path/to/s60/sdk/ ./build.sh
```

Or, reproducibly, with Docker (the SDK is a large archive.org download; the
GitHub Actions workflow caches it):

```sh
docker build -f docker/Dockerfile -t taskadmin-sdk .
chmod 777 out
docker run --rm -v "$PWD:/src:ro" -v "$PWD/out:/out" taskadmin-sdk
```

The build also leaves `out/TaskAdmin.exe` next to the SISX, for the
`C:\sys\bin` install path. The workflow in `.github/workflows/build.yml`
publishes `TaskAdmin.sisx` and `SHA256SUMS` as a GitHub Release tagged
`v<version>` on every push to `main`.
