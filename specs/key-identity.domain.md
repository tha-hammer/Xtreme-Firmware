# Key Identity Domain (125 kHz RFID and contact keys)

> **Responsibility:** Read, decode, save, emulate and write 125 kHz RFID tags and iButton or 1-Wire contact keys through a worker per modality and a protocol table per modality.
> **Confidence:** provisional — evidence supports two bounded contexts (low-frequency RFID in lib/lfrfid; contact keys in lib/ibutton and lib/one_wire) around a small shared kernel; they are mapped as one domain here until the shared persistence and pin-claim pieces exist.
> **Owns the motivating feature/change:** no

Notation legend: see `~/.claude/skills/DomainMap/references/diagram-and-grammar.md`.

## 1. Ubiquitous language

| Term | Kind | Meaning | Source (path) |
|---|---|---|---|
| LFRFIDWorker | aggregate | Mode state machine: read, write, emulate, raw | lib/lfrfid/lfrfid_worker_i.h:41-58 |
| ProtocolDict | entity | Registry and dispatch over protocol decoders; reused by iButton misc group | lib/toolbox/protocols/protocol_dict.c |
| iButtonKey | aggregate | Protocol id plus data buffer | lib/ibutton/ibutton_key.c |
| iButtonWorker | entity | Mode ticks with a one-slot message queue | lib/ibutton/ibutton_worker_i.h |
| iButtonProtocols | entity | Facade over dallas and misc protocol groups | lib/ibutton/ibutton_protocols.c |
| OneWireHost / Slave | entity | 1-Wire bus on the iButton pin | lib/one_wire/one_wire_host.c |
| Key file | value object | Saved key in flipper_format | lib/lfrfid/lfrfid_dict_file.c |
| gpio_ibutton | value object | Pin PB14 used by several features | targets/f7/furi_hal/furi_hal_resources.c:193 |

```ebnf
(* 3a vocabulary *)
RfidFeature = "ASK" | "PSK" ;
WriteResult = "OK" | "NoDetect" ;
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

    subgraph KEY["Key identity (boundary)"]
        AG1["«aggregate» LfrfidWorker"]:::aggregate
        AG2["«aggregate, anemic» IButtonKey"]:::gap
        AG3["«aggregate, missing» KeyFile"]:::gap
        IN1(["«in» IN1 LfrfidReadStart"]):::iface
        IN2(["«in» IN2 IButtonReadStart"]):::iface
        IN3(["«in» IN3 SaveKey"]):::iface
        OUT1(["«out» OUT1 RfidPinsAndTimers"]):::gap
        OUT2(["«out» OUT2 OtgPower"]):::gap
        EV1[/"«event» EV1 WorkerCallback"/]:::event
    end

    Scenes["External: app scenes and CLI"]:::external
    Hal["External: Platform HAL"]:::external
    Others["External: subghz mirror, js_gpio, thermo example"]:::external

    Scenes -->|calls| IN1 --> AG1
    Scenes -->|calls| IN2 --> AG2
    Scenes -->|calls| IN3 --> AG3
    AG1 --> OUT1 -->|calls| Hal
    AG2 -.->|"uses rfid pins and OTG (VIOLATION)"| OUT2 -.-> Hal
    Others -.->|"share PB14, no arbiter"| OUT1
    AG1 --> EV1
    AG2 --> EV1

    C1{{"C1 · idle before start"}}:::contract -.governs.-> IN1
    C2{{"C2 · key validated before use (TARGET)"}}:::contract -.governs.-> AG2
    C3{{"C3 · callback context per event (TARGET)"}}:::contract -.governs.-> EV1
    C4{{"C4 · one key file helper (TARGET)"}}:::contract -.governs.-> IN3
```

## 3. Grammar

```ebnf
(* 3b interfaces *)
IN1_LfrfidReadStart   = "lfrfid_worker_read_start" , "(" , worker , "," , readType , "," , callback , "," , context , ")" , "->" , "void" ;
IN2_IButtonReadStart  = "ibutton_worker_read_start" , "(" , worker , "," , key , ")" , "->" , "void" ;
IN3_SaveKey           = "lfrfid_dict_file_save" , "(" , dict , "," , protocol , "," , filename , ")" , "->" , ( true | false ) ;
OUT1_RfidPinsAndTimers = "furi_hal_rfid_tim_read_start" , "(" , frequency , "," , dutyCycle , ")" , "->" , "void" ;
OUT2_OtgPower         = "furi_hal_power_enable_otg" , "(" , ")" , "->" , "void" ;

(* 3c events *)
EV1_WorkerCallback    = "worker callback" , "(" , result , "," , context , ")" ;   (* runs on the worker thread; one context shared by all callbacks *)

(* 3d contracts *)
C1 = governs IN1_LfrfidReadStart
     requires  worker mode == Idle
     ensures   read callback fires with the decoded protocol id
     invariant a read is accepted only after the validate count is reached ;
(* TARGET: today validity is checked by the scene, not by the key *)
C2 = governs AG2_IButtonKey
     invariant protocol id is valid for the data buffer
     invariant a key is owned by one thread at a time ;
(* TARGET: today set_callback overwrites the shared context *)
C3 = governs EV1_WorkerCallback
     schema { result: WorkerResult, context: pointer per callback } ;
(* TARGET *)
C4 = governs IN3_SaveKey
     ensures   one helper writes header, version and protocol name for both modalities ;

(* 3e aggregates *)
AG1_LfrfidWorker = LFRFIDWorker , mode , protocolDict ;
(* anemic *) AG2_IButtonKey = iButtonKey , protocolId , data ;
(* missing *) (* TARGET *) AG3_KeyFile = fileType , version , protocolName , data ;
```

## 4. Aggregates

### AG1 · LfrfidWorker
- **Purpose:** Drive RFID capture and emulation through timers and decoders.
- **Root / boundary:** lib/lfrfid/lfrfid_worker.c with a mode table; events by thread flags.
- **Invariants enforced** (C1): idle assert on every start (compiled out in release builds if asserts are disabled, assumption).
- **Invariants leaking / unguarded:** one callback context for all callbacks; debug GPIO toggling is compiled into the read path (lfrfid_worker_modes.c:90,134-171).
- **Status:** aggregate

### AG2 · IButtonKey
- **Purpose:** Represent one contact key.
- **Root / boundary:** lib/ibutton/ibutton_key.c, only a protocol id and buffer.
- **Invariants enforced:** reset only.
- **Invariants leaking / unguarded:** validity is checked by the scene (ibutton_scene_read.c:33); the key pointer is shared between scene and worker thread with no lock found.
- **Status:** anemic

### AG3 · KeyFile
- **Purpose:** Shared persistence of keys for both modalities (missing).
- **Root / boundary:** none; lfrfid_dict_file.c and ibutton_protocols.c repeat open, header, write, close.
- **Invariants enforced:** none shared.
- **Invariants leaking / unguarded:** dialog text and delete calls are repeated in both app wrappers.
- **Status:** missing

## 5. Logic placement

| Logic | Current location (path) | Verdict | Target location |
|---|---|---|---|
| Protocol decode, encode, render | lib/lfrfid/protocols and lib/ibutton/protocols | correct | key-identity |
| Key save and load | lib/lfrfid/lfrfid_dict_file.c:9-44 and lib/ibutton/ibutton_protocols.c:134-160 | duplicated | shared key file helper |
| Save, load, delete wrappers with dialogs | applications/main/lfrfid/lfrfid.c:300-331 and applications/main/ibutton/ibutton.c:182-239 | duplicated | shared helper |
| Protocol-type menu building | applications/main/lfrfid/scenes/lfrfid_scene_save_type.c:21-30 and ibutton_scene_add_type.c:9-23 | duplicated | shared helper |
| Validity check after read | applications/main/ibutton/scenes/ibutton_scene_read.c:33 | misplaced: lfrfid validates inside its worker | worker |
| Indala legacy conversion | lib/lfrfid/lfrfid_dict_file.c:60-130 | misplaced: protocol logic in the file layer | lib/lfrfid/protocols |
| Dolphin deeds from scenes | applications/main/lfrfid/scenes/lfrfid_scene_read.c:78 | misplaced | event consumer |

## 6. Representative flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Sc as read scene
    participant W as LFRFIDWorker thread
    participant T as HAL timer capture
    participant D as ProtocolDict
    participant F as lfrfid_dict_file
    User->>Sc: Read
    Sc->>W: start thread and read_start
    W->>T: start ASK or PSK capture
    T->>D: feed level and duration
    D-->>W: protocol matched after validate count
    W-->>Sc: callback read done
    Sc->>F: save key to file
```

- **Coupling points:** lfrfid worker calls furi_hal_rfid directly; iButton worker toggles OTG power and RFID pins; Cyfral and Metakom use the RFID comparator; scenes read the xtreme favorite timeout (lfrfid_scene_emulate.c:38).
- **Hidden dependencies:** pin PB14 is also used by the Sub-GHz async mirror, js_gpio and an example app; OTG is not reference counted; start-thread then mode-start then stop pairing is a convention repeated in seven or more scenes.

## 7. Integration & ownership

| Talks to | Mechanism (direct call / shared table / event) | Direction | Notes |
|---|---|---|---|
| Platform HAL | direct call | this→that | no HAL port for workers |
| Storage | direct call | this→that | duplicated persistence |
| Sub-GHz, JS apps | shared pin | that→this | no arbiter |
| Power | direct call | this→that | OTG rail |
| Dolphin and xtreme settings | direct call and global read | this→that | from scenes |

- **Data this domain OWNS:** rfid and ibutton key files, raw capture files.
- **Data it only READS (owned elsewhere):** xtreme settings, the pin and OTG hardware.

## 8. Gaps & risks

| Gap | Evidence (path) | Severity | Target remedy |
|---|---|---|---|
| Shared pins, comparator and OTG rail with no arbiter | lib/ibutton/ibutton_worker_modes.c:78,101-102; lib/lfrfid/lfrfid_worker_modes.c:326 | high | Claim and release port in the platform |
| iButtonKey anemic and shared across threads | lib/ibutton/ibutton_key.c:3-43 | high | Move validation into the key, hand ownership to the worker |
| Save and load plumbing duplicated | lib/lfrfid/lfrfid_dict_file.c; lib/ibutton/ibutton_protocols.c | med | Shared key file helper |
| One callback context for all callbacks | lib/lfrfid/lfrfid_worker.c; lib/ibutton/ibutton_worker.c | med | Per-callback context |
| iButton write result is lossy | lib/ibutton/ibutton_worker_modes.c:130,142 | med | Return the full result enum |
| Debug GPIO in production read path | lib/lfrfid/lfrfid_worker_modes.c:90,134-171 | low | Compile out |
| Indala conversion in the file layer | lib/lfrfid/lfrfid_dict_file.c:60-130 | low | Move into the protocol |

## 9. Target design

N/A — not the owner of the motivating change.

## 10. Incremental refactor plan

1. Move the Indala conversion into its protocol file.
2. Create the shared key file helper and switch lfrfid first, then ibutton.
3. Replace the shared callback context with one per callback.
4. Move key validation into the iButton key and drop the scene check.
5. Use the platform claim port for RFID pins, PB14 and OTG once it exists.

## 11. Transition validation

| Principle | Result | Justification |
|---|---|---|
| Reduces coupling | pass | Shared persistence and pin claims replace copies |
| Clarifies ownership | pass | Key owns its validity; claims own pins |
| Reinforces a boundary | pass | Scenes stop doing domain checks |
| Avoids spreading legacy | pass | No new copy of the save sequence |

## 12. Required changes

- **Modify:** lib/lfrfid/lfrfid_dict_file.c, lib/ibutton/ibutton_protocols.c, lib/ibutton/ibutton_key.c, lib/ibutton/ibutton_worker.c, lib/lfrfid/lfrfid_worker.c, applications/main/lfrfid/lfrfid.c, applications/main/ibutton/ibutton.c.
- **Introduce:** key file helper, per-callback contexts, pin and power claim consumer.
- **Refactor:** protocol-type menu helper; move debug pins behind a flag.
- **Debt consciously accepted:** the two modalities stay in one domain file; unit-test coverage under applications/debug/unit_tests was not reviewed; lib/signal_reader and lib/pulse_reader are not used by this domain.
