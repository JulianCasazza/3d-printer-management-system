# 3D Printer Farm Management System

> A centralized management and monitoring system for a 3D printer farm, developed in Rust.

## Overview

This system was built as a solution to a problem at a 3D printer farm of my university. At the time, the farm had 9 Kuttercraft 3D printers (PK3 and PK3++ models), and they were operated manually, one by one, using SD cards. Constantly inserting and removing the cards caused physical wear on the boards' slots, and the workflow was inefficient: starting and monitoring each print required an operator physically present at each machine, and the print history was kept by hand on paper.

Our goal was to centralize the operation of all printers into a single program running on a laptop and remove the SD card from the usual workflow, while keeping the printers' original Marlin firmware intact so that the machines could still be used autonomously (for example, at events or conferences outside the lab network), unlike commercial alternatives such as Klipper.

The solution consisted of a Linux desktop application running on a laptop that is connected to the printers through USB serial ports (using a USB hub to reach all 9 printers from a single laptop). From a unified graphical interface, the operator can send G-code files to the printers, monitor them in real time and queue print jobs (including multiple copies of the same piece). Print history is stored digitally in a SQLite database.

## Project Context

- **Institution:** Facultad de Ingeniería de la Universidad de Buenos Aires (FIUBA).
- **Course:** Taller de Programación (Deymonnaz Chair)
- **Academic period:** 1C-2026 (development activities from May to August 2026)
- **Team size:** 4
- **Project type:** Academic team project with real clients — a collaboration between the Taller de Programación course (Computer Science Department) and faculty members of the Mechanical Engineering Department, supervised by a tutor.

## Key Features

- Centralized management of the 9 Kuttercraft printers from a single graphical interface, using serial communication over USB instead of SD cards.
- Starting and cancelling prints by sending G-code files to the printers (with native OS file dialogs to select the files).
- Real-time monitoring of each printer: progress, temperature, errors and status (available, printing, waiting for operator confirmation, cancelling).
- Print queue with assignment of jobs to available compatible printers, supporting multiple copies of the same file as a single job.
- Persistent print history (file, start/end dates, status, material used, processed lines) stored in SQLite.
- Pre-print analysis of G-code files and filament consumption calculation.
- Notification center.
- Original Marlin firmware kept intact, preserving the printers' autonomy and warranty.
- Docker packaging for easier installation on any lab computer.

## Demo

The following video showcases an earlier functional version of the application, demonstrating its core functionality and interaction with the 3D printers.

Some features and UI improvements described in this documentation were implemented in subsequent development stages and are not included in this recording.

▶️ [Watch the demo](demo/DEMO.md)

## Technical Stack
### Core Technologies
| Technology | Purpose |
|---|---|
| Rust | Main programming language, chosen for its concurrency model to handle 9 serial ports simultaneously |
| SQLite | Data persistence: printers, print history and print queue |
| Docker / Docker Compose | Two-stage reproducible image and orchestration of access to host hardware |
| Git, GitHub, GitHub Projects, GitHub workflows | Version control, code review through pull requests, task tracking and automated error tracking when pushing code |
| Marlin firmware / G-code | Printers' original firmware and the command language sent to them |
### Rust Libraries and Tooling
| Crate / Tool | Purpose |
|---|---|
| `serialport` | Cross-platform communication with the printers' USB serial ports |
| `eframe` / `egui` | Native graphical user interface (frontend) |
| `rusqlite` | Rust interface for SQLite database operations |
| `rfd` | Native OS dialogs for selecting G-code files |
| `mpsc` channels | Message passing between printer threads and the UI thread |
| `cargo fmt`, `cargo clippy`, `cargo doc`, `cargo test` | Formatting, linting, documentation generation and unit/integration testing |

## Architecture Overview

The application is a native Linux desktop program with a graphical layer decoupled from the logic layer. The GUI (built with egui/eframe) never accesses the hardware directly; it communicates with a central component, the **Scheduler**, exclusively through messages (`SchedulerMsg` towards the backend, `UiMsg` back to the UI).

The Scheduler's design is inspired by the actor pattern: each printer is represented by its own **JobThread**, with its own OS thread, state, serial connection and isolated message channel, so a blocking operation on one printer does not stop the rest of the farm or freeze the application. The print queue (**JobQueue**) runs on the main thread, assigning jobs to available compatible printers. Printers, queue and print history are persisted in a **SQLite** database.

![Task execution flow between UI, Scheduler, JobThread and Job](diagrams/flow_diagram.jpeg)

For further details, see [System Architecture](docs/architecture.md).

## My Contributions

While the overall architecture and design decisions were evaluated collaboratively by the entire team, my individual implementation work focused mainly on the graphical interface and its integration with the rest of the system. Most features exposed in the UI were implemented end to end, from the interface down to the serial protocol and the database:

- Modular control panel in egui/eframe, with global state management and asynchronous communication through channels to keep the UI thread stable.
- Real-time telemetry and firmware messages, sending G-code commands and extracting the data from Marlin's responses concurrently.
- Print control (file selection, start and cancel), including the related database state updates.
- Physical G-code transmission and streaming handshake with the Marlin firmware.
- Print queue and its underlying features.
- Database operations and configuration parameterization through a `.toml` file.

See [Individual Contributions](docs/my_contributions.md) for more details.

## Technical Highlights

- **Actor-inspired concurrency:** one JobThread per printer (more than 9 threads in total) coordinated by a Scheduler through message passing, so that a failure or blocking operation on one machine does not affect the rest of the farm.
- **Queue on the main thread, aligned with Rust's ownership model:** keeping the JobQueue and the printers' state on the same thread avoids Mutex locks on every UI frame and removes the risk of deadlocks.
- **Firmware autonomy:** unlike Klipper-based solutions, the original Marlin firmware is kept, so printers can still be used independently.
- **Testing and code quality:** more than 170 automated tests (unit and integration, including a simulated printer over a `Stream`) made it possible to carry out a full refactoring with documentation, formatting and zero linter warnings.

See [Technical Decisions](docs/technical_decisions.md).

## Project Status

Development took place from May to August 2026, concluding with the final validation tests and project presentation in August 2026.

### Future Work

- Push notifications with sound to alert the operator of a failure or the end of a print without having to look at the screen.
- Advanced statistics based on the data already persisted in the database (print times, failures, filament consumed) to detect patterns, optimize the farm's planning and generate usage charts over time.
- Connection via local WiFi as an alternative to USB cables, to reduce cabling between the laptop and the printers.
- Per-user sessions: registering operators and adding custom configuration for each one based on usage preferences or different materials.
- Full printer control by taking advantage of the extensive set of commands exposed by the Marlin firmware (e.g., pausing and resuming prints).

## Source Code Availability

The original source code is maintained in a private repository
owned by the course's GitHub organization.

This repository provides technical documentation of the project,
including its architecture, design decisions, and individual
contributions.

## Acknowledgments

- **Team "Rusteanos":** Julián Casazza, Joaquin Czerwiak, Cristina Machasilla and Mauricio Uribe Rollano.
- **Tutor:** Ing. Agustin Firmapaz.
- **Clients:** Ing. Eriel Fernández Galván and Ing. Gustavo Crescentini.
