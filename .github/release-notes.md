# TaskAdmin 1.0.10

* The launcher icon is now a simple blue tile with a white window glyph, and it
  is declared as a single icon. The previous package claimed two icons for an
  MBM that only holds one bitmap and its mask, so the application grid looked
  for a picture that was not there. Nothing is drawn inside the app.


## 1.0.9

* The interface is now in English: **Refresh**, **Close task**, **Kill task**,
  **Mark all read** and **Exit**.
* The right soft key really closes the app. It sends `EAknSoftkeyExit`, which
  the old handler ignored; both that and the menu entry now call `Exit()`.
* A task with an empty window caption is no longer `Task 17`. Rows show the
  owning process in brackets, and captionless ones are labelled `Java: ...`
  for the MIDlet runtime, `System: ...` for protected servers, or by their
  executable name, so a Java app and a native process can be told apart.
* New launcher icon (`TaskAdmin.mbm`, 44x44 with mask), installed to
  `\resource\apps` and registered through `CAPTION_AND_ICON_INFO`.

## 1.0.8

Makes the task manager usable on a real E51:

* App startup no longer panics (`E32USER-CBase 69/71`) and the list loads.
* **Matar tarea** now really terminates the process through
  `TApaTask::KillTask`; the app stays open and refreshes the list. The separate
  **Matar procesos** entry was removed because its extra code path crashed
  with `KERN-EXEC 3` while Avkon regained focus; `KillTask` already ends the
  owning process (and all its window groups).
* New **Marcar todo leido**: walks the global Inbox and the whole message
  store, clears every unread message and closes the app cleanly. The standby
  unread counter drops immediately.
* `PowerMgmt` is requested again and verified in the log (`powermgmt=yes`).
  Install through a patched installserver/Open4All or push `TaskAdmin.exe` to
  `C:\sys\bin` with the capabilities granted.

## 1.0.3

Fixes app startup failure: adds missing `NAME TADM`, `RSS_SIGNATURE` and `EIK_APP_INFO` to the resource file so standard resource IDs are generated and Cone/Avkon initializes the application framework cleanly. Uses `BaseConstructL(CAknAppUi::EAknEnableSkin)` and lets `CAknApplication` locate standard `/resource/apps/TaskAdmin.rsc`.

## 1.0.2

Removes `PowerMgmt` from the EXE. A self-signed SISX cannot be granted that
system capability on an unpatched phone, and the loader then refuses to start
the process at all - the icon appeared but nothing happened. **Cerrar tarea**
works without it; **Matar tarea** and **Matar procesos** now show
`PowerMgmt no disponible` instead of panicking. To get real kill support the
package must be signed with a developer certificate that grants `PowerMgmt`.

The resource-path and deferred-exit fixes from 1.0.1 are kept, and the log now
records `powermgmt=yes/no` right after `start`.

## 1.0.1

Fixes the startup "system error": the UI resource is now loaded explicitly from
`\resource\apps\TaskAdmin.rsc` instead of the default `\sys\bin\TaskAdmin.rsc`,
which is not where the SISX installs it. Exit is deferred to the idle loop so
the AppUi is fully constructed first, and startup steps are logged to
`C:\Data\TaskAdmin.log` for further diagnosis (`main`, `construct`, `base done`,
`start`, `tasks=N`, `dialog new`, `dialog execute`, `dialog done`).

## 1.0.0

Small task manager for the Nokia E51 / S60 3rd Edition FP1.

Install **`TaskAdmin.sisx`**. It is self-signed, so the phone needs the
installserver and Open4All patches that the other Resymbian packages already
use.

Open **Task Admin** from the application menu. The list shows the running
window groups; the Options menu offers:

* **Actualizar** - reread the task list;
* **Cerrar tarea** - polite close (`TApaTask::EndTask`);
* **Matar tarea** - hard close of the window group (`TApaTask::KillTask`);
* **Matar procesos** - kill every process with the same executable name as the
  selected task (`RProcess::Kill`).

`Matar procesos` is the one that can stop background agents and Java MIDlets,
but all Java MIDlets share the same runtime process: using it closes Discofi,
ResyGram and NotiHelper together. Try `Cerrar tarea` first. A small list of
system servers is protected so the menu cannot take down the phone itself.

The EXE requests `PowerMgmt`, needed to end tasks it did not create. Actions
are logged to `C:\Data\TaskAdmin.log` so failures can be reported from the
file manager.

This is the first release: no previous version, no protocol, no data format.
