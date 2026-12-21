# System Architecture

## 1. Architecture Overview

The system is a native Linux desktop application that runs on a single laptop connected to the farm's 9 Kuttercraft printers (PK3 and PK3++) through USB serial ports, using a USB hub to scale the connection to all printers. It follows an actor-inspired, multi-threaded architecture, developed entirely in Rust. The overall architecture and its core design decisions were evaluated and defined collaboratively by all members of the team prior to dividing component implementation.

Its main design principles are:

- **Decoupled presentation layer:** the graphical interface does not access the hardware; it only exchanges messages with the backend.
- **Actor-inspired concurrency:** each printer is represented by its own thread with isolated state, serial connection and message channel, communicating with the rest of the system exclusively through messages.
- **Firmware autonomy:** the printers keep their original Marlin firmware; the application communicates with it by sending G-code over serial, so the printers can still be used independently.
- **Reuse of the existing print flow:** once a queued job is dispatched to a printer, it is processed exactly like a direct print.

## 2. System Components

### 2.1 Graphical User Interface (Frontend)

- **Responsibility:** Presentation layer. Lets the user load G-code files, start and cancel prints, manage the queue and monitor each printer. It keeps its own state and updates it based on the messages it receives, showing in real time each printer's progress, temperature, errors and status (available, printing, waiting for operator confirmation, cancelling).
- **Technologies:** `eframe` / `egui`; `rfd` for native OS file dialogs to select G-code files.
- **Interactions:** Sends `SchedulerMsg` messages to the Scheduler and receives `UiMsg` messages back. Receives status events from the JobThreads through an `mpsc` channel. It never accesses the hardware directly.

### 2.2 Scheduler

- **Responsibility:** Central component that directs the distribution of work among the application's more than 9 threads. It is the main communication component between the visual layer and the most delicate tasks of the logic layer, such as the synchronous connection with a printer.
- **Technologies:** Rust threads and message passing.
- **Interactions:** A dedicated thread listens to messages coming from the visual layer; when they arrive, the Scheduler reacts and immediately delivers them to the corresponding actor, distinguishing between general-purpose tasks and tasks specific to a particular printer (JobThread). For each printer that starts a new job, the Scheduler spawns a new JobThread.

### 2.3 JobThread (one per printer)

- **Responsibility:** Represents a single printer. Manages the connection and communication with the printer and the persistence of the print's data.
- **Technologies:** Its own OS thread, `serialport` for USB serial communication, G-code with line numbering and XOR checksum for communication with Marlin.
- **Interactions:** Receives work from the Scheduler through its isolated message channel; communicates with the printer over the serial port; acts as the sender in the `mpsc` channel, emitting status events to the UI thread; records the print's data in SQLite.

### 2.4 JobQueue (Print Queue)

- **Responsibility:** Single structure that unifies the print queue and its planner. It centralizes the creation of future jobs (`PrintJob`s) and their assignment to compatible printers that are available, guaranteeing state consistency throughout the print's life cycle. A request for multiple copies of the same file is modelled as a single `PrintJob` that holds the desired quantity as an internal property.
- **Technologies:** Essentially a vector of `PrintJob`s with associated metadata, running on the application's main thread.
- **Interactions:** Checks the printers' state in response to specific triggering events (not on every UI frame). Once a `PrintJob` is dispatched to a printer, it follows the same flow as a direct print (Scheduler → JobThread). Pending jobs are persisted in the `cola` table.

### 2.5 Persistence (SQLite)

- **Responsibility:** Permanent storage of the information generated while the application runs: known printers, the job queue and the print history. The information persists between executions.
- **Technologies:** SQLite through `rusqlite`.
- **Interactions:** Used by the queue and by the JobThreads (final state of each print). See [Section 6](#6-data-persistence).

### 2.6 Other Components

The system also includes a custom logging system, a notification center and an orderly shutdown mechanism implemented through `Drop`.

## 3. Component Interaction

The GUI and the backend communicate only through messages: the GUI sends `SchedulerMsg` messages, which a dedicated Scheduler thread receives and forwards to the corresponding actor (a general-purpose task or a specific printer's JobThread). Each JobThread manages its printer's serial connection and reports state events back to the UI thread through an `mpsc` channel, and the UI updates the screen accordingly. The JobQueue runs on the main thread alongside the UI state, and when it assigns a job to a printer, that job enters the same flow as a direct print.

### 3.1 Task Execution Flow

The following sequence diagram shows how a task travels from the UI to the printer and how its results return to the UI:

![Task execution flow between UI, Scheduler, JobThread and Job](../diagrams/flow_diagram.jpeg)

1. The UI holds a `scheduler_tx` sender, used to send messages to the Scheduler.
2. To execute a task, the UI sends a message containing the job, the target printer's id and a `ui_tx` sender (`Job, printer_id, ui_tx`).
3. The Scheduler decides which JobThread should handle the task according to the printer id and forwards it the job together with the `ui_tx` sender (`Job, ui_tx`).
4. The JobThread executes the task (`Job`).
5. During and at the end of its execution, the job sends messages directly to the UI through `ui_tx`.

### 3.2 State Model

During a print, both the job and the printer change state, and together they form the complete state of the print. The transitions are not deterministic, since the events that occur during the print and the operator's decisions define the next state of both.

#### PrintJob States

![PrintJob state diagram](../diagrams/PrintJob_state_diagram.jpeg)

| Transition | Trigger |
|---|---|
| `Pending` → `Running` | A job is assigned to a compatible printer. |
| `Running` → `Finished` | The last copy of the `PrintJob` is assigned. |
| `Running` → `Cancelled / Aborted` | The operator decides to cancel or abort the job completely. |

A `PrintJob` remains in the `Pending` state until the last repetition of the job is assigned.

#### PrinterStatus States

![PrinterStatus state diagram](../diagrams/PrinterStatus_diagram.jpeg)

| Transition | Trigger |
|---|---|
| `Available` → `AwaitingStartConfirmation` | The queue assigns a job to the printer. |
| `AwaitingStartConfirmation` → `Operating` | The operator confirms the start. |
| `Operating` → `AwaitingResultRemoval` | Printing completes without errors. |
| `AwaitingResultRemoval` → `Available` | The operator removes the part (Ready). |
| `Operating` → `Cancelling` | `CancelPrintingJob` interrupts the print. |
| `Cancelling` → `Available` | Cancellation completes. |

An error in any operating state returns the printer directly to `Available`, informing the operator through a notification.

## 4. Core Workflows

### 4.1 Direct Print

1. The user selects a G-code file using the native OS file dialog and starts a print on a printer from the GUI.
2. The GUI sends the request to the Scheduler as a `SchedulerMsg`, including the job, the printer id and the `ui_tx` sender.
3. The Scheduler routes the job to the JobThread of that printer, which manages the serial connection and communication with the printer.
4. G-code lines are sent to the printer's Marlin firmware over USB serial, using line numbering and an XOR checksum to ensure that each line is not altered during transmission.
5. The JobThread sends status events (progress, temperature, errors, state) through the `mpsc` channel, and the GUI updates the screen in real time.
6. The print's data (file, start and end dates, status, material used and processed lines) is recorded in the print history (`ficha_impresiones`).

### 4.2 Queued Print (Batch / Multiple Copies)

1. The user creates a job in the queue, specifying the file, the number of copies and the compatible printers. It is stored as a single `PrintJob` and persisted in the `cola` table (number of copies, remaining copies, state and compatible printers).
2. When a specific triggering event occurs, the JobQueue iterates over its `PrintJob`s, comparing them with the printers' state, and assigns jobs to compatible printers that are available.
3. Once a `PrintJob` is dispatched and assigned to a printer, it is processed exactly like a direct print (Section 4.1).
4. The print process is iterated over the same `PrintJob` until the total number of copies is reached.

## 5. Concurrency and Synchronization

- **Actor-inspired model:** each printer is represented by its own JobThread, with its own OS thread, state, serial connection and isolated message channel, and communicates with the rest of the system exclusively through messages. A blocking operation on one printer therefore does not stop the rest of the farm or freeze the main application. In total, the application handles more than 9 threads.
- **Scheduler:** a dedicated thread listens to the messages from the visual layer and forwards them to the appropriate actor. For each printer that starts a new job, the Scheduler spawns a new JobThread.
- **UI updates:** message passing through an `mpsc` channel, where the JobThreads are the senders of state events and the main (UI) thread is the receiver.
- **JobQueue on the main thread:** the queue logic and its resource-assignment checks run directly on the program's main thread, based on three pillars:
  - **Low computational cost:** the queue is essentially a vector of `PrintJob`s with metadata; processing it means iterating that vector against the printers' state using O(1) operations, and it only runs in response to specific triggering events, not on every UI frame.
  - **Concurrent state control:** moving the queue to a dedicated thread would have forced the constant use of synchronization primitives (such as Mutex locks) on every frame to unify the internal state with the one displayed, increasing code complexity and latency without real performance benefits.
  - **Alignment with Rust's ownership model:** keeping the queue and the printers' state on the same thread allows passing mutable references naturally, avoiding concurrent access to shared memory, eliminating the risk of deadlocks and the need to duplicate data structures in memory.

## 6. Data Persistence

**Main database (SQLite, via `rusqlite`)**, mainly composed of the following tables:

| Table | Stored information |
|---|---|
| `impresoras` | Known printers, identified by their serial number; allows associating them with print jobs. |
| `cola` | Pending jobs: number of copies, remaining copies, state and compatible printers for each job. |
| `ficha_impresiones` | Print history: file, start and end dates, print status, material used and processed lines. |

The information persists between executions, so the print queue and the print history remain available after the application restarts.

**In Docker:** the database lives in the `rusteanos-data` volume, mounted at `/app/data`. It survives `docker compose build`, `up`, `down` and image rebuilds, and is only deleted with `docker compose down --volumes` (or `docker volume rm`).

**Configuration:** everything configurable lives in `config.toml`.

## 7. Error Handling

- **Fault isolation between printers:** since each printer runs in its own thread, operations on one machine (such as a pause or a failure) do not interfere with the rest of the fleet.
- **Transmission integrity:** G-code lines are sent with line numbering and an XOR checksum to ensure they are not altered during USB transmission.
- **Error visibility:** the GUI shows each printer's errors and state in real time, including a "waiting for operator confirmation" state.
- **Return to a safe state:** an error in any operating state returns the printer directly to `Available` and informs the operator through a notification (see [PrinterStatus States](#printerstatus-states)).
- **Notification center:** centralizes the notifications shown to the operator.
- **Orderly shutdown:** the system shuts down in an orderly way, implemented through `Drop`.

## 8. Deployment and Infrastructure

**Requirements (native execution):**

- Linux (the application depends on host modules and resources and on Linux as its operating system).
- Rust (`cargo`).
- Access to the printers' USB serial ports.

```console
cargo build --release   # build
cargo run --release     # run
cargo test              # run the tests
```

**Docker deployment:** the application is packaged in a Docker image that bundles the binary with its dependencies, so the user does not have to install them manually. The image is built in two stages: the first uses a heavy image with all the build tools to compile the code, and the second copies only the final result into a much lighter image. Because the GUI and the printers are host resources, the container configuration exposes them: it shares the display server to show the application window, gives access to the USB serial ports to detect and communicate with the printers, and persists the database in a volume so that the history and the queue survive container restarts. The `Dockerfile` installs several libraries required by eframe/egui to open a window on the host.

Requirements: Linux as the host OS, `docker compose`, and the repository in a folder.

```console
cd project_folder/
docker compose build
docker compose up -d

docker compose up --build          # build and start in one step, showing logs
docker compose logs -f rusteanos   # view logs
docker compose stop                # stop the containers, keeping them
docker compose down                # stop and remove the containers
```

**Hardware:** a single laptop connected through a USB hub to the farm's 9 Kuttercraft printers (PK3 and PK3++ models) running Marlin firmware.

## 9. Limitations and Considerations

- **Linux only:** despite being packaged as a container, the application behaves like a native Linux desktop program with direct hardware access rather than an isolated, contained service, due to its dependence on host modules and resources and on Linux as its operating system.
- **USB-only connectivity:** the printers' native WiFi module has an insufficient transfer rate for sending code lines, causing print failures due to material cooling; local WiFi connection is planned as future work.
- **Partial printer control:** full control using the extensive set of Marlin commands (e.g., pausing and resuming prints) is planned as future work.
- **Planned features:** push notifications with sound, advanced statistics and usage charts, and per-user sessions.
