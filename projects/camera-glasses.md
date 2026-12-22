# New software for old camera glasses

A pair of camera glasses still worked, but the software no longer supported them. I built a small Android app that gets the videos off them, so the glasses stay in use instead of becoming waste.

**This page is a write-up. It holds no source code and no app file.** The code is private, and there is no download.

Numbers on this page are as of December 2026.

## Why

Hardware often outlives its software. The camera, the battery and the buttons still work, but the app no longer supports them. Then a good device ends up in a drawer, and later in the trash.

I like the other way: keep the hardware and write the missing software. It takes time instead of new materials, and one more device stays out of the waste.

## At a glance

| | |
|---|---|
| What | An Android app that brings an old pair of camera glasses back into use |
| Who it is for | Personal use |
| Status | Personal project, private. Used with the real glasses in December 2026 |
| Built with | Java, Android, Bluetooth Low Energy. PowerShell for the build and test scripts |
| Size | 37 Java source files. 3 test suites |

## What it does

- A home screen with two actions: pair and unpair.
- It lists the videos on the glasses and copies them to the phone's gallery.
- It can turn a video from the glasses into a normal flat one. That runs on the phone.
- It leaves the recordings on the glasses alone. Deleting one is a separate button that has to be pressed on purpose.

## Hard parts, and how I handled them

### 1. Never lose a video

**The problem.** The videos exist in one place: on the glasses. A bug that deletes or damages one cannot be undone.

**What I built.**

- The normal path only lists and copies. It never deletes or changes a recording.
- Deleting is a separate, explicit action behind its own check.
- The app has safety gates, and the gates have their own tests.

### 2. Testing without the hardware in hand

**The problem.** The glasses are old and no longer made. They are not something to try bugs on.

**What I built.**

- One test suite covers the safety gates and the data handling.
- One runs a full sync over a simulated link.
- One plays whole sessions from start to finish on a computer. It runs 589 checks.
- So many mistakes show up on a computer, before the app talks to the real glasses.

### 3. Notes first

- The project keeps a written plan and handoff notes.
- A new working session starts from those notes, not from memory.

## Left out on purpose

- The name of the glasses and of their maker. This is a personal project, and it is not connected to them.
- How the app talks to the glasses.
- All source code and the app file.
