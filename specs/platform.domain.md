# Platform Domain

> **Responsibility:** Wrap FreeRTOS as the FURI kernel API (threads, locks, records, pubsub, logging, crash handling) and expose the STM32WB55 hardware as furi_hal peripherals plus chip drivers.
> **Confidence:** firm for furi/ and furi_hal; provisional for lib/drivers and applications/drivers (the external CC1101 driver lives under applications/ but is hardware-level code).
> **Owns the motivating feature/change:** no

Notation legend: see `~/.claude/skills/DomainMap/references/diagram-and-grammar.md`. Evidence was gathered by read-only code reading on 2026-12-25; nothing was built or run.

## 1. Ubiquitous language

| Term | Kind | Meaning | Source (path) |
|---|---|---|---|
| FuriThread | aggregate | FreeRTOS task wrapper with a state machine (stopped, starting, running) | furi/core/thread.c |
| Record | entity | Named service-locator entry with holder count | furi/core/record.c |
| PubSub | entity | Synchronous fan-out of void pointer payloads | furi/core/pubsub.c |
| FuriHalBus | value object | Peripheral clock gate id | targets/f7/furi_hal/furi_hal_bus.h |
| SpiBusHandle / I2cBusHandle | entity | Exclusive-acquire handle for a shared bus | targets/f7/furi_hal/furi_hal_spi_config.c |
| furi_check / furi_crash | event | Fatal assert path that writes fault data and resets | furi/core/check.c |
| Chip driver | entity | Register-level code for CC1101, ST25R3916, BQ25896, BQ27220, LP5562 | lib/drivers |
| Boot sequence | value object | furi_init, furi_hal_init_early, furi_hal_init, flipper_init | targets/f7/src/main.c |

```ebnf
(* 3a vocabulary *)
Thread      = "FuriThread" , state ;
State       = "Stopped" | "Starting" | "Running" ;
Record      = name , data , holdersCount ;
HalBus      = "FuriHalBus" , busId ;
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

    subgraph PLATFORM["Platform domain (boundary)"]
        AG1["«aggregate» FuriThread"]:::aggregate
        AG2["«aggregate» RecordRegistry"]:::aggregate
        AG3["«aggregate, missing» PeripheralClaim"]:::gap
        IN1(["«in» IN1 CreateRecord"]):::iface
        IN2(["«in» IN2 OpenRecord"]):::iface
        IN3(["«in» IN3 SpawnThread"]):::iface
        IN4(["«in» IN4 AcquireSpiHandle"]):::iface
        OUT1(["«out» OUT1 ReadAppSettings"]):::gap
        OUT2(["«out» OUT2 StartServiceTable"]):::gap
        EV1[/"«event» EV1 PubSubMessage"/]:::event
    end

    Apps["External: every service and app"]:::external
    Xtreme["External: Xtreme customization"]:::external
    Runtime["External: App runtime"]:::external
    Storage["External: Storage"]:::external

    Apps -->|calls| IN1
    Apps -->|calls| IN2
    Apps -->|calls| IN3
    Apps -->|calls| IN4
    IN1 --> AG2
    IN2 --> AG2
    IN3 --> AG1
    IN4 --> AG3
    AG1 --> EV1
    AG2 -.->|"boot reads settings (VIOLATION)"| OUT1 -->|calls| Xtreme
    AG2 -.->|"boot starts services (VIOLATION)"| OUT2 -->|calls| Runtime
    OUT2 -.->|"opens storage at boot (VIOLATION)"| Storage

    C1{{"C1 · blocks until created, IN2"}}:::contract -.governs.-> IN2
    C2{{"C2 · thread state invariant"}}:::contract -.governs.-> AG1
    C3{{"C3 · callbacks under lock"}}:::contract -.governs.-> EV1
    C4{{"C4 · no upward settings read (TARGET)"}}:::contract -.governs.-> OUT1
```

## 3. Grammar

```ebnf
(* 3b interfaces *)
IN1_CreateRecord    = "furi_record_create" , "(" , name , "," , data , ")" , "->" , "void" ;
IN2_OpenRecord      = "furi_record_open" , "(" , name , ")" , "->" , dataPointer ;   (* blocks forever if absent *)
IN3_SpawnThread     = "furi_thread_alloc_ex" , "(" , name , "," , stackSize , "," , callback , "," , context , ")" , "->" , FuriThread ;
IN4_AcquireSpiHandle = "furi_hal_spi_acquire" , "(" , busHandle , ")" , "->" , "void" ;
OUT1_ReadAppSettings = "xtreme_settings" , "." , field ;          (* today a global read from furi_hal_light.c *)
OUT2_StartServiceTable = "flipper_start_service" , "(" , serviceEntry , ")" , "->" , "void" ;

(* 3c events *)
EV1_PubSubMessage   = "publish" , "{" , topic , payloadPointer , "}" ;   (* synchronous, publisher thread *)

(* 3d contracts *)
C1 = governs IN2_OpenRecord
     requires  record name is registered by some service
     ensures   record holders count is incremented
     invariant no timeout exists, caller blocks until the provider calls create ;
C2 = governs AG1_FuriThread
     requires  state == Stopped before any setter
     invariant stack size is a multiple of 4
     invariant priority is in range ;
C3 = governs EV1_PubSubMessage
     invariant subscribers run in the publisher thread while the pubsub mutex is held
     invariant a callback that publishes on the same pubsub deadlocks ;
(* TARGET: today furi_hal_light.c and flipper.c read the settings global directly *)
C4 = governs OUT1_ReadAppSettings
     ensures   no platform source includes xtreme/xtreme.h
     ensures   behaviour switches arrive as injected parameters ;

(* 3e aggregates *)
AG1_FuriThread = FuriThread , state , appId , stackSize , priority ;
AG2_RecordRegistry = Record , { Record } ;   (* dict plus mutex, void pointer data *)
(* missing: no reference-counted claim of a peripheral exists *)
(* TARGET *) AG3_PeripheralClaim = busId , refCount ;
```

## 4. Aggregates

### AG1 · FuriThread
- **Purpose:** Safe lifecycle of a kernel task.
- **Root / boundary:** the opaque struct in furi/core/thread.c; setters assert the stopped state (thread.c:141-218).
- **Invariants enforced** (C2): stopped-state setters, stack size multiple of 4, priority range.
- **Invariants leaking / unguarded:** service marking and app id are plain flags with no ownership model.
- **Status:** aggregate

### AG2 · RecordRegistry
- **Purpose:** Name-to-service lookup used by every service (14 RECORD names, each defined in the owning service header).
- **Root / boundary:** furi/core/record.c dict guarded by a mutex; destroy only erases when holders count is zero (record.c:96).
- **Invariants enforced** (C1): create asserts empty data; open blocks until ready.
- **Invariants leaking / unguarded:** data is a void pointer with no type safety; open on a record that never appears hangs forever.
- **Status:** anemic regarding typing, aggregate regarding lifecycle

### AG3 · PeripheralClaim
- **Purpose:** Reference-counted ownership of a shared peripheral clock (missing today).
- **Root / boundary:** furi_hal_bus enable/disable has no count; AHB checks are commented out (furi_hal_bus.c:185-191).
- **Invariants enforced:** none.
- **Invariants leaking / unguarded:** two users can disable each other (digital_sequence, pulse_reader, cc1101_ext all enable and disable buses).
- **Status:** missing

## 5. Logic placement

| Logic | Current location (path) | Verdict | Target location |
|---|---|---|---|
| Crash handling, fault data, reset | furi/core/check.c:163-175 | correct | platform |
| Chip protocol on a HAL bus | lib/drivers with bus wiring in targets/f7/furi_hal/furi_hal_power.c:76 | correct | platform |
| Storage file migration list at boot | furi/flipper.c:59-93 | misplaced: application policy in kernel bootstrap | storage-formats |
| Boot splash drawing | furi/flipper.c:96-103 | misplaced: UI in kernel bootstrap | ui-input |
| RGB backlight gated by a user setting | targets/f7/furi_hal/furi_hal_light.c:47 | misplaced: HAL reads app settings | xtreme-customization via injection |
| GPIO mode introspection | applications/services/rpc/rpc_gpio.c:88-179 and applications/services/cli/cli_command_gpio.c:123-153 | duplicated: no HAL query exists | platform |
| DMA and timer sequencing | lib/digital_signal/digital_sequence.c:60-97, lib/pulse_reader/pulse_reader.c:8-35 | misplaced: HAL-level work outside the HAL | platform |

## 6. Representative flow

```mermaid
sequenceDiagram
    autonumber
    actor Boot as main()
    participant K as furi_init
    participant H as furi_hal_init
    participant F as flipper_init
    participant R as RecordRegistry
    participant S as Service thread
    Boot->>K: furi_init
    Boot->>H: furi_hal_init_early then furi_hal_init
    Boot->>F: flipper_init
    F->>S: start storage first
    F->>F: migrate files, load xtreme settings and assets
    F->>S: start remaining services
    S->>R: furi_record_create
    Note over R: clients block in furi_record_open until ready
```

- **Coupling points:** furi/flipper.c:2-9,40-47 includes applications.h, storage, gui internals, bt, power, desktop, dolphin, u2f, archive and xtreme headers; furi_hal_light.c:6 includes xtreme/xtreme.h; lib/drivers/rgb_backlight.c:22 includes storage.
- **Hidden dependencies:** the record registry is a global singleton; storage must start first (flipper.c:122); furi_init must run before the scheduler; bus enables are uncounted.

## 7. Integration & ownership

| Talks to | Mechanism (direct call / shared table / event) | Direction | Notes |
|---|---|---|---|
| Every domain | direct call to furi and furi_hal API | that→this | intended; platform is the lowest layer |
| Xtreme customization | direct read of a global struct | this→that | VIOLATION: furi_hal_light.c:47 and flipper.c boot sequence |
| App runtime | direct include of the generated service table | this→that | boot ordering owned by the kernel bootstrap |
| Storage | direct call at boot | this→that | flipper.c:130-145 |
| Radio and NFC libs | shared SPI and clock bus | that→this | no arbitration; lib/digital_signal and lib/pulse_reader bypass the HAL |

- **Data this domain OWNS:** thread table, record registry, HAL peripheral state, RTC fault data.
- **Data it only READS (owned elsewhere):** xtreme settings fields (should not), storage for migrations.

## 8. Gaps & risks

| Gap | Evidence (path) | Severity | Target remedy |
|---|---|---|---|
| Kernel bootstrap depends upward on applications, gui, storage and xtreme | furi/flipper.c:2-9,40-47 | high | Move service wiring and migrations into an app-runtime boot module; platform keeps only furi_init and HAL init |
| HAL and driver read app settings and storage | targets/f7/furi_hal/furi_hal_light.c:6,47; lib/drivers/rgb_backlight.c:22 | high | Pass the backlight mode in through a HAL setter called by the settings owner |
| No peripheral claim, bus enable has no reference count | targets/f7/furi_hal/furi_hal_bus.c:185-191 | med | Add a counted acquire and release (AG3 target) |
| Libs and services use LL registers directly | lib/digital_signal/digital_sequence.c:60-97; applications/services/rpc/rpc_gpio.c:88 | med | Add furi_hal query and sequencing ports, then migrate callers |
| PubSub publishes under a lock and open blocks forever | furi/core/pubsub.c:84-94; furi/core/record.c:105-122 | med | Document, add timeout variant of open, publish outside the lock |

## 9. Target design

N/A — the motivating change (global settings decoupling) is owned by xtreme-customization; this domain only receives the removal of its upward reads.

## 10. Incremental refactor plan

1. Replace the settings read in furi_hal_light.c with a setter that the settings owner calls after load; behaviour unchanged.
2. Move the rgb_backlight settings load out of lib/drivers into the settings owner.
3. Extract the migration list and boot splash from furi/flipper.c into an app-runtime boot hook; keep call order.
4. Add a furi_hal GPIO mode query and switch rpc_gpio and the CLI to it.
5. Add reference counting to bus enable and disable, then migrate digital_signal and pulse_reader.

## 11. Transition validation

| Principle | Result | Justification |
|---|---|---|
| Reduces coupling | pass | Removes five upward include groups from the lowest layer |
| Clarifies ownership | pass | Settings and migrations move to their owners; HAL owns bus claims |
| Reinforces a boundary | pass | Platform stops including applications headers |
| Avoids spreading legacy | pass | New ports are narrow functions, no new globals |

## 12. Required changes

- **Modify:** furi/flipper.c, targets/f7/furi_hal/furi_hal_light.c, lib/drivers/rgb_backlight.c, targets/f7/furi_hal/furi_hal_bus.c, applications/services/rpc/rpc_gpio.c, applications/services/cli/cli_command_gpio.c.
- **Introduce:** counted peripheral claim, GPIO mode query, backlight setter, boot hook owned by app runtime.
- **Refactor:** move migrations and splash out of the kernel bootstrap; route DMA and timer use through HAL ports.
- **Debt consciously accepted:** targets/f18 was not inspected and is assumed to mirror f7; void pointer record typing stays because changing it touches every service.
