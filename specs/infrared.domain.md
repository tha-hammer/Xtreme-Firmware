# Infrared Domain

> **Responsibility:** Decode, encode, store and replay infrared remote signals, and offer learn, send, universal brute-force and remote-file editing to users and RPC.
> **Confidence:** firm for lib/infrared and the main app; provisional for applications/system/ir_remote, which forks the signal and remote model.
> **Owns the motivating feature/change:** no

Notation legend: see `~/.claude/skills/DomainMap/references/diagram-and-grammar.md`.

## 1. Ubiquitous language

| Term | Kind | Meaning | Source (path) |
|---|---|---|---|
| InfraredMessage | value object | Protocol, address, command | lib/infrared/encoder_decoder/infrared.h |
| InfraredRawSignal | value object | Timings, frequency, duty | lib/infrared/worker/infrared_worker.h |
| InfraredSignal | aggregate | Tagged union of message or raw | applications/main/infrared/infrared_signal.c:29-35 |
| InfraredRemote | aggregate | Named list of signals backed by an .ir file | applications/main/infrared/infrared_remote.c:16-20 |
| InfraredWorker | entity | RX and TX thread state machine | lib/infrared/worker/infrared_worker.c:30-77 |
| InfraredBruteForce | entity | Universal remote database sender | applications/main/infrared/infrared_brute_force.c |
| Universal database | value object | Eight .ir asset files (tv, ac, audio and others) | applications/main/infrared/resources/infrared/assets |

```ebnf
(* 3a vocabulary *)
WorkerState = "Idle" | "RunRx" | "RunTx" | "WaitTxEnd" | "StopTx" | "StartTx" ;
IrFile      = "IR signals file" , version , { signal } ;
```

## 2. Interface & Contract Boundary Map

```mermaid
flowchart LR
    classDef aggregate fill:#ffe6cc,stroke:#d79b00,color:#000;
    classDef iface     fill:#dae8fc,stroke:#6c8ebf,color:#000;
    classDef contract  fill:#d5e8d4,stroke:#82b366,color:#000,stroke-dasharray:4 3;
    classDef event     fill:#fff2cc,stroke:#d6b656,color:#000;
    classDef external  fill:#f5f5f5,stroke:#999,color:#666;
    classDef gap       fill:#f8cecc,stroke:#b85450,color:#000,stroke-width:2px;

    subgraph IR["Infrared (boundary)"]
        AG1["«aggregate» InfraredSignal"]:::aggregate
        AG2["«aggregate» InfraredRemote"]:::aggregate
        AG3["«aggregate» InfraredWorker"]:::aggregate
        IN1(["«in» IN1 StartRx"]):::iface
        IN2(["«in» IN2 TransmitSignal"]):::iface
        IN3(["«in» IN3 AppendSignal"]):::iface
        OUT1(["«out» OUT1 InfraredHal"]):::iface
        OUT2(["«out» OUT2 NotificationBlink"]):::gap
        EV1[/"«event» EV1 ReceivedSignal"/]:::event
    end

    Scenes["External: app scenes, CLI, RPC"]:::external
    IrRemote["External: ir_remote app, forked model"]:::gap
    Hal["External: Platform HAL"]:::external
    Notif["External: UI and input (notification)"]:::external

    Scenes -->|calls| IN1 --> AG3
    Scenes -->|calls| IN2 --> AG1
    Scenes -->|calls| IN3 --> AG2
    AG3 --> OUT1 -->|calls| Hal
    AG3 -.->|"blink in a lib worker (VIOLATION)"| OUT2 -.-> Notif
    IrRemote -.->|"copies signal and remote code"| AG1
    AG3 --> EV1 -->|"worker thread callback"| Scenes

    C1{{"C1 · idle before rx or tx"}}:::contract -.governs.-> IN1
    C2{{"C2 · signal validated on read"}}:::contract -.governs.-> AG1
    C3{{"C3 · received signal shape"}}:::contract -.governs.-> EV1
    C4{{"C4 · one transmit path (TARGET)"}}:::contract -.governs.-> IN2
```

## 3. Grammar

```ebnf
(* 3b interfaces *)
IN1_StartRx        = "infrared_worker_rx_start" , "(" , worker , ")" , "->" , "void" ;
IN2_TransmitSignal = "infrared_signal_transmit" , "(" , signal , ")" , "->" , "void" ;   (* blocking path, a second path exists through the worker *)
IN3_AppendSignal   = "infrared_remote_append_signal" , "(" , remote , "," , signal , "," , name , ")" , "->" , ( true | false ) ;
OUT1_InfraredHal   = "furi_hal_infrared_async_rx_start" , "(" , ")" , "->" , "void" ;
OUT2_NotificationBlink = "notification_message" , "(" , notification , "," , sequence , ")" , "->" , "void" ;

(* 3c events *)
EV1_ReceivedSignal = "InfraredWorkerReceivedSignalCallback" , "(" , context , "," , workerSignal , ")" ;

(* 3d contracts *)
C1 = governs IN1_StartRx
     requires  worker state == Idle
     ensures   the received callback fires on a decoded or raw signal
     invariant stop is called only after the callback is cleared ;
C2 = governs AG1_InfraredSignal
     requires  message is valid for its protocol on file read
     invariant a raw signal has timings, frequency and duty ;
C3 = governs EV1_ReceivedSignal
     schema { context: pointer, signal: InfraredWorkerSignal } ;
(* TARGET: today a worker path and a blocking path share one hardware singleton with no arbiter *)
C4 = governs IN2_TransmitSignal
     ensures   all transmission goes through one component
     ensures   a second transmit is rejected or queued ;

(* 3e aggregates *)
AG1_InfraredSignal = InfraredSignal , ( message | rawSignal ) ;
AG2_InfraredRemote = InfraredRemote , name , path , { signalName } ;
AG3_InfraredWorker = InfraredWorker , WorkerState , callbacks ;
```

## 4. Aggregates

### AG1 · InfraredSignal
- **Purpose:** One replayable signal, decoded or raw.
- **Root / boundary:** infrared_signal.c tagged union with read and save.
- **Invariants enforced** (C2): validated on file read (infrared_signal.c:45,141).
- **Invariants leaking / unguarded:** setters and save do not validate; the validity function is used only by the CLI (TODO at infrared_signal.c:247); the raw getter returns an internal pointer.
- **Status:** aggregate

### AG2 · InfraredRemote
- **Purpose:** A named set of signals stored as a file.
- **Root / boundary:** infrared_remote.c stores only signal names; signals live in the file.
- **Invariants enforced:** index bounds and name consistency inside functions.
- **Invariants leaking / unguarded:** every mutation opens storage itself; only the batch rewrite is atomic (temp file plus rename, infrared_remote.c:160-211).
- **Status:** fragmented — model and persistence are fused

### AG3 · InfraredWorker
- **Purpose:** RX and TX state machine over the HAL.
- **Root / boundary:** infrared_worker.c.
- **Invariants enforced** (C1): idle asserts at start.
- **Invariants leaking / unguarded:** it opens the notification record and blinks LEDs (infrared_worker.c:9,60,238).
- **Status:** aggregate

## 5. Logic placement

| Logic | Current location (path) | Verdict | Target location |
|---|---|---|---|
| Protocol table behind one header | lib/infrared/encoder_decoder/infrared.c:47-158 | correct | infrared |
| .ir serialization | applications/main/infrared/infrared_signal.c:11-27,141,288 | correct | infrared |
| Signal and remote model copy | applications/system/ir_remote/infrared_signal.c and infrared_remote.c | duplicated: older API | shared module |
| Transmit start and stop sequence | applications/system/ir_remote/ir_remote_app.c:131-401 and applications/main/infrared/infrared_app.c:351-405 | duplicated | one transmit service |
| Worker output to signal conversion | applications/main/infrared/infrared_app.c:450-472 | misplaced: factory logic in the app | infrared_signal |
| Debounce interval | applications/main/infrared/infrared_app.c:9,356-359 | misplaced: domain rule in the app | transmit service |
| Universal database paths | applications/main/infrared/scenes/infrared_scene_universal_tv.c:10 | misplaced: hard-coded in scenes | brute force module |

## 6. Representative flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Sc as learn scene
    participant W as InfraredWorker
    participant H as HAL capture ISR
    participant App as infrared app
    participant Rm as InfraredRemote
    User->>Sc: Learn
    Sc->>W: set callback, rx start
    H->>W: capture timings
    W->>W: decode or keep raw
    W-->>App: received signal callback
    App->>Sc: custom event signal received
    Sc->>Rm: append signal, write file
```

- **Coupling points:** infrared_app_i.h includes furi_hal_infrared and scenes call HAL debug and auto-detect setters; last-settings code drives the OTG power rail; scenes award dolphin deeds; the worker uses the notification service; ir_remote includes the main app's last-settings source file.
- **Hidden dependencies:** TIM2, TIM1 and DMA2 channels are a HAL singleton shared by the worker and the blocking transmit path; protocol table order must match the enum; the main app and the start app compile the same sources twice.

## 7. Integration & ownership

| Talks to | Mechanism (direct call / shared table / event) | Direction | Notes |
|---|---|---|---|
| Platform HAL | direct call | this→that | two transmit paths |
| Storage | direct call | this→that | in the remote model |
| UI and input | direct call | this→that | worker blink, scenes |
| Power | direct call | this→that | OTG for an external module |
| ir_remote app | copied source | that→this | forked model |
| RPC | direct call | that→this | load file and button press |

- **Data this domain OWNS:** .ir remote files, last settings, universal asset files.
- **Data it only READS (owned elsewhere):** none notable; no xtreme settings use was found.

## 8. Gaps & risks

| Gap | Evidence (path) | Severity | Target remedy |
|---|---|---|---|
| ir_remote forks the signal and remote model | applications/system/ir_remote/infrared_signal.c; infrared_last_settings.c includes a main-app source | high | One shared model module |
| Two transmit paths over one HAL singleton | lib/infrared/worker/infrared_transmit.c:51-56; infrared_worker.c:492 | high | One transmit component with exclusion |
| Lib worker depends on the notification service | lib/infrared/worker/infrared_worker.c:9,238 | med | Report states by callback, blink in the app |
| Remote persistence fused with model | applications/main/infrared/infrared_remote.c:135-418 | med | Repository port |
| Validation not enforced on save | applications/main/infrared/infrared_signal.c:247 | med | Validate in setters and save |
| HAL debug and OTG calls in the app | applications/main/infrared/infrared_last_settings.c:103-132 | med | Move into a platform-facing adapter |
| Hard-coded universal paths and deeds in scenes | applications/main/infrared/scenes | low | Configuration and events |

## 9. Target design

N/A — not the owner of the motivating change.

## 10. Incremental refactor plan

1. Make the validity function run in setters and on save; keep behaviour for valid input.
2. Replace the worker's notification calls with a state callback and blink from the app.
3. Extract one transmit start and stop module from infrared_app.c and use it from ir_remote.
4. Replace the forked ir_remote model with the shared one, one function group at a time.
5. Put a repository in front of remote file access.

## 11. Transition validation

| Principle | Result | Justification |
|---|---|---|
| Reduces coupling | pass | Removes lib-to-notification and source-level includes |
| Clarifies ownership | pass | One owner of the model and of transmission |
| Reinforces a boundary | pass | Persistence behind a port |
| Avoids spreading legacy | pass | No third copy of the model |

## 12. Required changes

- **Modify:** lib/infrared/worker/infrared_worker.c, lib/infrared/worker/infrared_transmit.c, applications/main/infrared/infrared_app.c, infrared_signal.c, infrared_remote.c, applications/system/ir_remote.
- **Introduce:** transmit component, remote repository, shared model module.
- **Refactor:** move conversion factory into the signal; move debounce into transmit.
- **Debt consciously accepted:** protocol probing order stays; CLI internals and per-protocol decoder state machines were not analysed.
