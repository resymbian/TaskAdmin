# TaskAdmin

A lightweight task manager for Symbian S60 3rd Edition (Nokia E51).

## Features

- Lists running tasks and owning processes.
- Close or kill tasks (`TApaTask::EndTask` / `KillTask`), with protected system processes.
- **Mark all read**: clears the unread flag on all Inbox/message-store entries.

## Install

1. Requires a hacked Symbian phone (`installserver` / Open4All, since it uses `PowerMgmt`).
2. Download `TaskAdmin.sisx` from [Releases](../../releases), copy it to the phone, and install it.

## Build

Built with the same S60 3rd FP1 Docker SDK as [NotiHelper](https://github.com/resymbian/NotiHelper).
