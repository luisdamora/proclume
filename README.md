# ProcLume

*Illuminate your system.*

ProcLume is a graphical process manager for Linux, starting with Ubuntu. Its goal is to help you spot a resource spike, trace it to the process responsible, and decide what to do next.

**Status — Planning.** This repository currently contains the project outline. There is no runnable build yet.

## First milestone

- Browse running processes by name, PID, CPU usage, and memory usage.
- Filter by name or PID and sort by resource usage without losing the selected process as values refresh.
- Inspect a process in a side panel with its parent, command, and recent resource usage.
- Request a graceful exit, with a separate confirmation for force quitting.

## Design principles

**Keep the list readable.** Use aligned numbers, clear focus states, and compact history charts. Give users a way to pause live updates while inspecting a row.

**Make the keyboard a first-class input.** Search, navigate, inspect, and return to the list without reaching for the mouse.

**Measure the monitor.** Track ProcLume's own CPU and memory use at idle and under load. Reduce sampling when the window is hidden.

## Technical direction

- **Language** — [Rust](https://www.rust-lang.org/)
- **Interface** — [GPUI](https://www.gpui.rs/)
- **Initial target** — Ubuntu on Linux

## Feedback

[Open an issue](https://github.com/luisdamora/proclume/issues) with a process-management task you find difficult today. Include what you were trying to identify and which information would have helped.
