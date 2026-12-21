# Technical Decisions and Engineering Challenges

## 1. Overview

The main technical challenges of the project came from having to manage 9 printers concurrently from a single laptop while keeping their original Marlin firmware: handling 9 serial ports at the same time without one printer blocking the others, reliably transmitting G-code over USB, and automating batch printing through a queue.

All architectural choices and design decisions documented below were evaluated and agreed upon collaboratively by the entire team, with active participation from every member, regardless of who was subsequently assigned to implement each component. The following sections describe these decisions and the engineering challenges faced during development.

## 2. Design Decisions

### 2.1 Rust application keeping the original Marlin firmware

**Context**

The client required the printers to keep the ability to work independently at events or conferences outside the lab network. Market solutions require replacing the original firmware with a "client-host" one, making the printer completely dependent on an external controller.

**Alternatives Considered**

- **Local servers (OctoPrint):** use a microcomputer for each printer. Robust, but they require a high hardware investment per machine and are not optimized for massive concurrency from a single host (such as a laptop).
- **Distributed-processing firmware (Klipper):** moves G-code processing from the printer's board to an external PC. It increases speed, but requires replacing the factory firmware, removing the physical interface (screen/knob) and the machine's ability to work autonomously.
- **Manufacturer's proprietary solution (KutterKlipper):** native Kuttercraft solution based on Klipper with dedicated hardware to control up to four machines simultaneously. Its architecture is usually hard to extend for custom integrations with historical databases and advanced monitoring.

**Decision**

Develop a Rust application that handles the native concurrency of the 9 serial ports in a single process, communicating with the printers' original Marlin firmware.

**Rationale**

Keeping the original Marlin firmware preserves the hardware's warranty and autonomy. Rust was chosen for its concurrency model, suitable for handling 9 serial ports simultaneously, which allowed handling them safely from a single process without sacrificing the firmware's autonomy.

**Trade-offs**

- The printers remain usable independently and the client's requirement is met.
- The speed gains offered by Klipper are not obtained.

### 2.2 USB serial communication instead of SD cards or the native WiFi module

**Context**

The existing workflow relied on physically swapping SD cards, and the printers' native WiFi module was also available.

**Alternatives Considered**

- **SD cards (existing workflow):** constant insertion and removal causes accelerated mechanical wear on the boards' slots and on the cards themselves, causing permanent physical damage that requires replacing electronic components.
- **Native WiFi module:** its transfer rate is insufficient given the latency of sending code lines, causing print failures due to material cooling.

**Decision**

Use serial communication over USB, with a USB hub to scale the connection to all 9 printers from a single laptop.

**Rationale**

Centralizing file transfer over USB avoids the physical degradation caused by SD cards, reducing electronic waste and the need to buy spare parts, while avoiding the transfer-rate problems of the native WiFi module.

**Trade-offs**

It requires cabling between the laptop and the printers; local WiFi connection is planned as future work precisely to reduce this cabling.

### 2.3 Actor-inspired Scheduler with one JobThread per printer

**Context**

The system has to deal with scalability and concurrency over 9 serial ports simultaneously, where operations such as the synchronous connection with a printer can block.

**Decision**

Implement a central component, the Scheduler, inspired by the actor pattern: each printer is represented by its own JobThread, with its own OS thread, state, serial connection and isolated message channel, communicating with the rest of the system exclusively through messages. A Scheduler thread listens to the messages from the visual layer and delivers them to the corresponding actor. The GUI is decoupled from the backend and communicates with the Scheduler only through messages (`SchedulerMsg` / `UiMsg`), without accessing the hardware directly.

**Rationale**

A blocking operation on one printer does not stop the rest of the farm or freeze the main application, and the operations of one machine (such as a pause or a failure) do not interfere with the rest of the fleet.

### 2.4 Unifying the print queue and its planner in a single `JobQueue`

**Context**

The project needed a print queue and a planner to assign queued jobs to printers.

**Decision**

Unify the behaviour of the print queue and its planner in a single `JobQueue` structure, which centralizes the creation of future jobs (`PrintJob`s) and their assignment to available compatible printers. The queue is conceived as a space where a job waits to be assigned to a printer: once dispatched, its processing is identical to that of direct prints (pre-existing functionality).

**Rationale**

The planner's behaviour is small and strictly dependent on the queue's state. Treating dispatched jobs as direct prints maximized the reuse of the existing architecture without adding unnecessary complexity to the program flow, while guaranteeing state consistency throughout the print's life cycle.

### 2.5 Modelling multiple copies as a single `PrintJob`

**Context**

Requests may require several copies of the same document.

**Alternatives Considered**

A strict 1:1 relationship between pending physical prints and `PrintJob` instances.

**Decision**

Model requests for multiple copies of the same document as a single `PrintJob` that encapsulates the desired quantity as an internal property. The queue schedules a single element regardless of whether 1, 5 or N copies are required, iterating the print process over the same object until the total quantity is satisfied.

**Rationale**

This abstraction keeps the queue structure compact and optimizes its processing.

### 2.6 Running the `JobQueue` on the main thread

**Context**

The queue logic and its resource-assignment checks need to be consistent with the printers' state shown to the user.

**Alternatives Considered**

Moving the queue to a dedicated thread.

**Decision**

Execute the `JobQueue` logic (and its resource-assignment checks) directly on the program's main thread.

**Rationale**

- **Low computational cost:** the queue is essentially a vector of `PrintJob`s with metadata. Processing it means iterating that vector against the printers' state using O(1) operations, and the check does not run continuously on every UI frame but in response to specific triggering events.
- **Concurrent state control:** a dedicated thread would have forced the constant use of synchronization primitives (such as Mutex locks) on every frame to unify the internal state with the one displayed to the user, increasing code complexity and latency without real performance benefits.
- **Alignment with Rust's ownership model:** keeping the queue and the printers' state on the same thread allows passing mutable references naturally, avoiding mutual concurrent access to shared memory, eliminating the risk of deadlocks and the need to duplicate data structures in memory.

### 2.7 Two-stage Docker packaging with access to host resources

**Context**

The system had to be easy to distribute and install on lab computers, avoiding the need for users to install all the dependencies themselves.

**Decision**

Package the application in a two-stage Docker image (a heavy build image with all the compilation tools, and a much lighter final image containing only the result) orchestrated with Docker Compose. The container configuration shares the host's display server, gives access to the USB serial ports and persists the database in a volume.

**Rationale**

It bundles the binary with its dependencies and makes it easier for the solution to be deployed/installed on any lab computer.

**Trade-offs**

Despite being packaged as a container, the application ends up behaving like a native Linux desktop program with direct hardware access rather than a contained, isolated service, because it depends on host modules and resources and on Linux as its operating system.

## 3. Engineering Challenges

### 3.1 Concurrent management of 9 serial ports

**Problem**

Managing 9 printers simultaneously over serial ports from a single laptop, where a blocking operation on one printer could stop the rest of the farm or freeze the application.

**Approach**

The concurrency model was designed around ideas from the actor pattern, isolating each printer's state, serial connection and message channel, and routing all communication through messages.

**Solution**

A Scheduler that distributes work among more than 9 threads, one JobThread per printer, and an `mpsc` channel through which the JobThreads send state events to the UI thread. The queue was kept on the main thread to avoid Mutex locks (see [2.3](#23-actor-inspired-scheduler-with-one-jobthread-per-printer) and [2.6](#26-running-the-jobqueue-on-the-main-thread)).

**Outcome**

Rust's concurrency model made it possible to handle the 9 serial ports safely from a single process, without sacrificing the autonomy of the printers' original firmware.

### 3.2 Reliable G-code transmission to Marlin

**Problem**

Sending G-code files to the printers over USB serial while ensuring that the lines are not altered during transmission and that the system respects the hardware's limitations.

**Approach**

Implementing the line numbering and checksum protocol as the foundation of the system, and validating the communication protocol through simulation and in-situ tests.

**Solution**

Line numbering and XOR checksum (computed over each byte of a command) for every G-code line. Unit tests covering file parsing, the construction of the data needed to communicate with Marlin and line-count management; integration tests using a `Stream` that simulates both actors (the application and the printer), including the firmware's responses and behaviour; and manual tests at the workshop with the PK3 and PK3++ printers to validate commands and the physical connection.

### 3.3 Accumulated technical debt

**Problem**

As features were added, some functions grew beyond a reasonable size, making them harder to read and to cover with tests.

**Approach**

An explicit refactoring stage was added to the project, supported by the existing automated test suite.

**Solution**

A full refactoring of the codebase with a limit on lines per function, documentation (`cargo doc`), formatting (`cargo fmt`) and zero linter warnings (`cargo clippy`).

**Outcome**

Having more than 170 automated tests before the refactoring made it possible to modify the internal structure of entire modules with confidence, verifying at each step that the system's external behaviour did not change and without introducing functional regressions.

### 3.4 Git branch conflicts across file systems

**Problem**

Conflicts were detected between Git branches whose names differed only in upper/lower case, because some team members developed on file systems that are not case-sensitive.

**Approach / Solution**

A branch naming convention was established.

**Outcome**

The naming convention avoided this type of problem.

## 4. Lessons Learned

- **Plan explicitly for refactoring:** technical debt grows as features are added; incorporating an explicit refactoring stage (function size limit, documentation, zero linter warnings) kept the codebase readable and testable.
- **Build a broad test suite before refactoring:** having more than 170 automated tests is what made it possible to restructure entire modules with confidence.
- **Peer code review catches problems early:** requiring every pull request to be approved by at least one other team member made it possible to detect logic errors and questionable design decisions early, preventing them from propagating to other parts of the system.
- **Define conventions for heterogeneous environments:** a branch naming convention prevented conflicts caused by case-insensitive file systems.
- **Rust fits concurrent hardware control:** its concurrency model proved suitable for handling multiple serial ports safely from a single process.
