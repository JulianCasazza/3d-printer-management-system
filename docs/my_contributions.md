# Individual Contributions

## 1. Role and Responsibilities

- **Team size:** 4 members (team "Rusteanos"): Julián Casazza, Joaquin Czerwiak, Cristina Machasilla and Mauricio Uribe Rollano.

- **Role:** Developer — participated alongside all team members in evaluating the system's architecture and design decisions, and was mainly responsible for implementing the graphical interface and its integration with the rest of the system.
- **Main areas of responsibility:**
  - Graphical interface built with egui/eframe: application state, printer visualization and selection, user actions, telemetry and firmware messages.
  - Communication between the UI and the backend through channels, keeping the UI thread stable.
  - Serial transmission of G-code to the printers and the streaming handshake with the Marlin firmware.
  - Print queue and its underlying features.
  - Database operations related to these features (state updates, printer information).
  - Configuration parameterization through a `.toml` file.

While the overall architecture and design decisions were evaluated and agreed upon jointly by the whole team, my implementation work started from the graphical interface and extended across the stack: each feature exposed in the UI required implementing the corresponding logic behind it, from serial communication with the printers to the persistence of the results in the database. For this reason, several of the contributions below are vertical features that span the UI, the concurrency layer, the serial protocol and the database.

## 2. Technical Contributions

### 2.1 Modular Control Panel and UI Concurrency

**Objective**

Provide a single graphical interface from which the operator can manage and monitor all the printers of the farm, without the UI freezing while the backend performs blocking operations such as serial communication.

**Responsibilities**

Design and implementation of the control panel, management of the application's global state on the UI side, and asynchronous communication between the UI and the backend.

**Implementation**

- Modular control panel built with egui/eframe.
- Printer visualization and selection, with each printer's state shown in real time.
- Actionable controls (start print, cancel print, select G-code file, among others), each wired to its corresponding backend action.
- Management of the application's global state on the UI side, updated from the messages received from the backend.
- Asynchronous communication through channels, so that work involving the printers runs outside the UI thread and its results are delivered back as messages, keeping the UI thread stable.

**Result**

A unified control panel from which the operator manages the farm's printers, with a responsive interface that is not blocked by operations on the printers.

### 2.2 Real-Time Telemetry and Firmware Messages

**Objective**

Show the operator each printer's telemetry and the messages reported by the Marlin firmware in real time.

**Responsibilities**

End-to-end implementation of the feature: from querying the printer over serial to displaying the information in the UI.

**Implementation**

Although its impact is mainly visual and on the user experience, this feature required working with the serial communication protocol:

- Sending G-code commands to the printers to request their information.
- Extracting the relevant data from Marlin's responses.
- Handling these requests concurrently for each printer, delivering the results to the UI through channels without blocking it.
- Displaying the telemetry (such as temperatures) and the firmware messages in the control panel.

**Result**

The operator can monitor the state of every printer and the messages reported by its firmware from the control panel, without having to be physically in front of each machine.

### 2.3 Print Control: File Selection, Start and Cancel

**Objective**

Allow the operator to select a G-code file and start or cancel a print on a specific printer from the interface.

**Responsibilities**

End-to-end implementation of these actions: UI controls, the backend logic they trigger and their impact on the database.

**Implementation**

- File selection and start/cancel controls in the control panel.
- Propagation of each action from the UI to the backend through messages.
- Database operations required by these actions, such as updating the state of the print and of the printer involved.

**Result**

Prints can be started and cancelled from the interface, with their state consistently reflected both in the UI and in the database.

### 2.4 Physical Transmission and Streaming Handshake

**Objective**

Transmit G-code files to the printers over USB serial in a reliable way.

**Responsibilities**

Implementation of the G-code streaming to the printers and the handshake with the Marlin firmware during transmission.

**Implementation**

- Initiated serial communication by sending an initial handshake command (such as the G-code homing command).
- Received and parsed Marlin's response to verify effective two-way communication before streaming.
- Granted the green light to begin streaming the G-code file contents.

**Result**

The program confirms that the printer is receiving G-code commands properly and returning valid responses.

### 2.5 Print Queue

**Objective**

Automate the assignment of print jobs to the available printers, including batch printing of multiple copies, reducing the operator's repetitive work.

**Responsibilities**

Implementation of the print queue and its underlying features.

**Implementation**

- `JobQueue` structure unifying the print queue and its planner, following the design described in [Technical Decisions](technical_decisions.md#24-unifying-the-print-queue-and-its-planner-in-a-single-jobqueue).
- Creation of `PrintJob`s, with requests for multiple copies of the same file modelled as a single job.
- List of compatible printers for each job and assignment of jobs to compatible printers that are available.
- Reuse of the direct-print flow once a job is dispatched to a printer.
- Persistence of pending jobs in the database (`cola` table).
- `PrintJob`s history panel.

**Result**

The operator can queue jobs, including multiple copies of the same piece, and the system assigns them to the available compatible printers without the need to start each print manually.

### 2.6 Database Operations

**Objective**

Persist the information required by the features above so that it remains consistent and available between executions.

**Responsibilities**

Implementation of the database operations associated with the features I developed.

**Implementation**

- State updates derived from the print lifecycle (e.g., when starting or cancelling a print).
- Persistence of printer information.
- Persistence of the print queue.

**Result**

The printers' information, the queue and the state of the prints remain consistent with what the operator sees in the interface and persist between executions.

### 2.7 Configuration Parameterization via TOML

**Objective**

Centralize the application's configurable parameters in a single file instead of hard-coding them.

**Responsibilities**

Implementation of the configuration loading from `config.toml`.

**Implementation**

At the beginning of program execution, parameters are loaded from the configuration file to capture settings that can change over time.
The extracted parameters are:
- SQLite database file path (`.db` file).
- Maximum number of simultaneous printer connections the program can handle.
- Serial connection baud rate.
- Default `use_filament` flag, which toggles whether actual material is used during a printing session.
- Specific response timeouts used before diagnosing a no-response error.

**Result**

All the application's configurable parameters live in `config.toml`, so the system can be adjusted without modifying the source code.

## 3. Collaboration and Integration

The team followed an iterative and incremental development methodology, a hybrid approach combining aspects of the prototyping model and spiral development, with weekly feedback from both the client and the tutor.

- **Communication with the client:** initial contact by email, followed by an in-person meeting at the place where the printers are used to understand the user's workflow. During development, email was used for simple and concrete questions, and in-person meetings at the printing workshop were held to test, discuss, demonstrate and exchange ideas in more depth.
- **Internal coordination:** Google Drive, Google Docs and Google Sheets for collaborative documentation and organization, and internal team meetings at least twice a week to exchange ideas, organize the work and divide tasks.
- **Code workflow:**
  1. A task is assigned to a member and reflected on the GitHub Projects dashboard with its progress status, priority and other data.
  2. A branch is created for each feature, where the corresponding changes and commits are added.
  3. When the feature is finished, a pull request is opened against the target branch, allowing the other members to review the new code and discuss it if necessary.
  4. At least one other team member must review and approve the pull request before it is merged.
  5. The progress is then reflected on GitHub Projects.
- **Quality and tracking:** GitHub workflows for better error tracking when pushing code to the remote repository, and GitHub Projects for monitoring errors and managing the tasks dedicated to fixing them.
- **Validation:** developers were responsible for automated and manual tests; the clients acted as final validators in the acceptance tests and provided critical feedback during development (including verifying that the GUI was intuitive); the tutor supervised the test and validation plan.

Architectural definitions and design decisions were discussed and evaluated by all team members together before assigning concrete implementation tasks to individual developers. Because the UI acted as the entry point for most user workflows, my work also required close coordination with the rest of the team across backend boundaries. Changes in the interface—such as displaying telemetry or exposing start/cancel buttons—needed to align cleanly with the serial communication channels, print queue logic, and SQLite persistence layer. Working through feature branches, pull requests, and peer code reviews helped keep these interfaces consistent and prevented regressions during integration.

## 4. Technical Skills Applied

### Programming Languages

- Rust

### Libraries and Frameworks

- `eframe` / `egui` (graphical interface)
- TOML configuration files
- `serialport` (USB serial communication)
- `rusqlite` / SQLite (persistence)
- `rfd` (native file dialogs)
- Docker and Docker Compose
- `cargo fmt`, `cargo clippy`, `cargo doc`, `cargo test`
- Git, GitHub, GitHub Projects

### Concepts and Engineering Practices

- Concurrent programming with OS threads and message passing (`mpsc` channels), inspired by the actor pattern
- Serial communication with Marlin firmware using G-code, line numbering and XOR checksum
- Data persistence with SQLite
- Unit testing and integration testing with a simulated device
- Refactoring, linting and code documentation
- Iterative and incremental development, feature branches and peer code review through pull requests

## 5. Key Learnings

Lessons learned by the team during the project:

- **Value of peer code review:** requiring each pull request to be approved by at least one team member made it possible to detect logic errors and questionable design decisions early, preventing them from propagating to other parts of the system.
- **Importance of a broad test suite before refactoring:** having more than 170 automated tests before the refactoring stage made it possible to modify the internal structure of entire modules with confidence.
- **Managing technical debt:** as features were added, some functions grew too large; an explicit refactoring stage (line limit per function, documentation and zero linter warnings) was incorporated.
- **Conventions across environments:** conflicts between Git branches whose names differed only in case (due to case-insensitive file systems) led to establishing a branch naming convention.

Personal learnings:

- Designing for concurrency in Rust: using message-passing channels to isolate blocking serial I/O from the egui rendering thread reinforced how to structure concurrent state safely without degrading user experience.
- GUI features rarely stay strictly visual: implementing seemingly straightforward UI features (like displaying live telemetry or wiring a cancel button) required going deep into the full stack—serial protocols, Marlin's response format, concurrent channels, and SQLite state updates—to ensure the interface stayed accurate and responsive.
- Working directly with real clients is a side of engineering that typical university projects do not usually cover. Early feedback and validation made iteration far more efficient, especially as requirements shifted and new needs emerged over time.
