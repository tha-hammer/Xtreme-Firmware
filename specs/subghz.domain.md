# Sub-GHz Domain

> **Responsibility:** Receive, decode, store and re-transmit sub-GHz radio signals by turning pulse streams into protocol keys and back, including presets, frequencies and .sub files.
> **Confidence:** firm for lib/subghz; provisional for the app and satellite apps (subghz_remote, subghz_playlist) because they copy the transmit facade instead of sharing it.
> **Owns the motivating feature/change:** no

Notation legend: see `~/.claude/skills/DomainMap/references/diagram-and-grammar.md`.

## 1. Ubiquitous language

| Term | Kind | Meaning | Source (path) |
|---|---|---|---|
| SubGhzProtocol | entity | Decoder and encoder vtable for one protocol (147 files) | lib/subghz/types.h:70-85 |
| SubGhzReceiver | aggregate | One decoder slot per registered protocol | lib/subghz/receiver.c:25-36 |
| SubGhzTransmitter | entity | Wraps one encoder | lib/subghz/transmitter.h |
| SubGhzEnvironment | entity | Keystore, rainbow tables, protocol registry | lib/subghz/environment.h |
| SubGhzRadioDevice | entity | Internal or external CC1101 abstraction | lib/subghz/devices/devices.h |
| SubGhzSetting | entity | Frequency lists, hopper list, presets | lib/subghz/subghz_setting.h |
| SubGhzTxRx | aggregate | App-level facade owning worker, receiver, preset, state | applications/main/subghz/helpers/subghz_txrx_i.h |
| .sub file | value object | Saved key or raw capture in flipper_format | lib/subghz/types.h:13-22 |

```ebnf
(* 3a vocabulary *)
TxRxState = "Idle" | "Rx" | "Tx" | "Sleep" ;
SubFile   = "Flipper SubGhz Key File" | "Flipper SubGhz RAW File" ;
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

    subgraph SG["Sub-GHz (boundary)"]
        AG1["«aggregate» SubGhzTxRx"]:::aggregate
        AG2["«aggregate» SubGhzReceiver"]:::aggregate
        AG3["«aggregate, missing» TxPolicy"]:::gap
        IN1(["«in» IN1 StartRx"]):::iface
        IN2(["«in» IN2 DecodePulse"]):::iface
        IN3(["«in» IN3 StartTx"]):::iface
        OUT1(["«out» OUT1 RadioDevice"]):::iface
        OUT2(["«out» OUT2 DirectHalCall"]):::gap
        OUT3(["«out» OUT3 SaveSubFile"]):::iface
        EV1[/"«event» EV1 DecodedSignal"/]:::event
    end

    Apps["External: subghz app scenes, remote, playlist, CLI, JS"]:::external
    Hal["External: Platform HAL"]:::external
    Storage["External: Storage"]:::external

    Apps -->|calls| IN1 --> AG1
    Apps -->|calls| IN3 --> AG1
    AG1 --> OUT1 -->|calls| Hal
    Apps -.->|"bypass device layer (VIOLATION)"| OUT2 -.-> Hal
    AG1 --> IN2 --> AG2 --> EV1
    EV1 -->|"callback to scene"| Apps
    Apps --> OUT3 -->|calls| Storage
    AG1 -.->|"region check scattered"| AG3

    C1{{"C1 · rx and tx states exclusive"}}:::contract -.governs.-> IN1
    C2{{"C2 · decode honours filter flags"}}:::contract -.governs.-> IN2
    C3{{"C3 · one TX allowed rule (TARGET)"}}:::contract -.governs.-> AG3
    C4{{"C4 · callback shape"}}:::contract -.governs.-> EV1
```

## 3. Grammar

```ebnf
(* 3b interfaces *)
IN1_StartRx      = "subghz_txrx_rx_start" , "(" , txrx , ")" , "->" , "void" ;
IN2_DecodePulse  = "subghz_receiver_decode" , "(" , receiver , "," , level , "," , duration , ")" , "->" , "void" ;
IN3_StartTx      = "subghz_txrx_tx_start" , "(" , txrx , "," , flipperFormat , ")" , "->" , ( Ok | Error ) ;
OUT1_RadioDevice = "subghz_devices_start_async_rx" , "(" , device , "," , callback , "," , context , ")" , "->" , "void" ;
OUT2_DirectHalCall = "furi_hal_subghz_is_tx_allowed" , "(" , frequency , ")" , "->" , ( true | false ) ;
OUT3_SaveSubFile = "subghz_save_protocol_to_file" , "(" , subghz , "," , flipperFormat , "," , path , ")" , "->" , ( true | false ) ;

(* 3c events *)
EV1_DecodedSignal = "SubGhzReceiverCallback" , "(" , receiver , "," , decoderBase , "," , context , ")" ;

(* 3d contracts *)
C1 = governs IN1_StartRx
     requires  state != Rx
     requires  state != Sleep
     ensures   state == Rx
     invariant keystore and tables are loaded before the receiver is created ;
C2 = governs IN2_DecodePulse
     requires  protocol flags match the receiver filter
     ensures   the decoder callback fires when a protocol completes ;
(* TARGET: today the check is in three places and the txrx wrapper is a stub *)
C3 = governs AG3_TxPolicy
     ensures   one function answers whether a frequency may be transmitted
     ensures   every app and library calls only that function ;
C4 = governs EV1_DecodedSignal
     schema { receiver: SubGhzReceiver, decoder: SubGhzProtocolDecoderBase, context: pointer } ;

(* 3e aggregates *)
AG1_SubGhzTxRx = SubGhzTxRx , worker , environment , receiver , preset , TxRxState ;
AG2_SubGhzReceiver = SubGhzReceiver , { decoderSlot } , filter ;
(* missing *) (* TARGET *) AG3_TxPolicy = region , frequencyRanges ;
```

## 4. Aggregates

### AG1 · SubGhzTxRx
- **Purpose:** One consistent radio session: environment, worker, preset and state.
- **Root / boundary:** helpers/subghz_txrx_i.h with state asserts (subghz_txrx.c:185-186).
- **Invariants enforced** (C1): not-Rx and not-Sleep asserts before starting Rx.
- **Invariants leaking / unguarded:** the receiver getter is marked as to be used only by raw decode (subghz_txrx.h:362); the raw format data pointer is mutated by the app (subghz_i.c:296); the app also holds a god struct SubGhz mixing UI and state (subghz_i.h:55-112).
- **Status:** aggregate

### AG2 · SubGhzReceiver
- **Purpose:** Dispatch pulses to protocol decoders.
- **Root / boundary:** lib/subghz/receiver.c.
- **Invariants enforced** (C2): filter flags checked before feed.
- **Invariants leaking / unguarded:** duplicate removal, history trimming and repeater dispatch live in the scene (subghz_scene_receiver.c:120-175).
- **Status:** aggregate

### AG3 · TxPolicy
- **Purpose:** Region and frequency rule for transmitting (missing).
- **Root / boundary:** none; checks are in subghz_i.c:110, subghz_last_settings.c:145 and subghz_tx_rx_worker.c:246; the txrx wrapper is a stub (subghz_txrx.c:652-660).
- **Invariants enforced:** none consistently.
- **Invariants leaking / unguarded:** a global rolling-counter multiplier is read from the HAL inside 10 protocol encoders.
- **Status:** missing

## 5. Logic placement

| Logic | Current location (path) | Verdict | Target location |
|---|---|---|---|
| Decode dispatch by filter | lib/subghz/receiver.c:61-68 | correct | subghz |
| Filtering, duplicate removal, trimming | applications/main/subghz/scenes/subghz_scene_receiver.c:120-175 | misplaced: policy in a scene | receiver or history in lib |
| Whole txrx facade | applications/main/subghz/helpers/subghz_txrx.c and applications/system/subghz_remote/helpers/txrx/subghz_txrx.c | duplicated: 722 and 671 lines | one shared facade |
| Radio device loader | applications/system/subghz_playlist/helpers/radio_device_loader.c and applications/system/js_app/modules/js_subghz/radio_device_loader.c | duplicated | one shared loader |
| TX allowed check | applications/main/subghz/subghz_i.c:110 and subghz_last_settings.c:145 | duplicated | TxPolicy |
| Save to .sub | applications/main/subghz/subghz_i.c:281-318 | misplaced: persistence policy in the app | lib with storage-formats port |
| Direct HAL calls | applications/main/subghz/subghz_cli.c (23), debug test views (33) | misplaced: bypass devices layer | subghz_devices |

## 6. Representative flow

```mermaid
sequenceDiagram
    autonumber
    participant Scene as receiver scene
    participant TX as SubGhzTxRx
    participant Dev as radio device
    participant W as SubGhzWorker
    participant R as SubGhzReceiver
    participant H as history
    Scene->>TX: rx_start
    TX->>Dev: start async rx
    Dev->>W: level and duration into stream buffer
    W->>R: decode pulse
    R-->>Scene: decoder callback
    Scene->>H: add to history
    Scene->>Scene: user saves, subghz_save_protocol_to_file
```

- **Coupling points:** the app depends on gui, dialogs and notification in subghz_i.h; reads xtreme settings (subghz.c:382); cc1101_ext.c reads an xtreme setting; lib/subghz_setting.c calls the HAL.
- **Hidden dependencies:** one physical radio with no arbitration across CLI, app, playlist, remote and JS; global protocol registry; keystore must load before receiver allocation; extended-frequency and power amp are global HAL flags.

## 7. Integration & ownership

| Talks to | Mechanism (direct call / shared table / event) | Direction | Notes |
|---|---|---|---|
| Platform HAL | direct call | this→that | via devices layer, but bypassed by cli and tests |
| Storage | direct call | this→that | persistence in the app |
| Xtreme customization | direct read of global struct | this→that | favorite timeout, GPS, SPI handle |
| UI and input | direct call | this→that | scenes |
| subghz_remote, subghz_playlist, js_app | copied code | that→this | duplicated facade |

- **Data this domain OWNS:** .sub files, setting_user, last_subghz.settings, keeloq manufacturer keys, rainbow tables.
- **Data it only READS (owned elsewhere):** region data and rolling-counter flag in the HAL, xtreme settings.

## 8. Gaps & risks

| Gap | Evidence (path) | Severity | Target remedy |
|---|---|---|---|
| Transmit facade copy-pasted across apps | applications/main/subghz/helpers/subghz_txrx.c; applications/system/subghz_remote/helpers/txrx/subghz_txrx.c | high | Extract one shared facade module |
| TX-allowed rule scattered, wrapper is a stub | applications/main/subghz/subghz_i.c:110; subghz_txrx.c:652-660 | high | One TxPolicy function |
| Encoders read global rolling-counter multiplier from the HAL | lib/subghz/protocols/keeloq.c and 9 others | high | Pass the multiplier as encoder input |
| UI and domain state mixed in god struct | applications/main/subghz/subghz_i.h:55-112 | med | Split view state from radio state |
| Receive policy lives in a scene | applications/main/subghz/scenes/subghz_scene_receiver.c:120-175 | med | Move to history and receiver |
| Direct HAL use in CLI and tests | applications/main/subghz/subghz_cli.c | med | Use the devices layer |
| No radio arbitration | lib/subghz/devices/registry.c | med | Single owner or claim for the radio |
| Driver reads xtreme setting | applications/drivers/subghz/cc1101_ext/cc1101_ext.c:228 | low | Inject handle selection |

## 9. Target design

N/A — not the owner of the motivating change.

## 10. Incremental refactor plan

1. Add one TxPolicy function and make the three existing callers use it.
2. Pass the rolling-counter multiplier into encoders as a parameter, defaulting to the HAL value.
3. Move duplicate removal and history trimming from the scene into the history module.
4. Diff the two txrx facades, merge into one shared module, and point subghz_remote at it.
5. Share the radio device loader between playlist and the JS module.

## 11. Transition validation

| Principle | Result | Justification |
|---|---|---|
| Reduces coupling | pass | Removes HAL reads from protocol code |
| Clarifies ownership | pass | One owner for TX policy and the facade |
| Reinforces a boundary | pass | Scenes stop holding domain policy |
| Avoids spreading legacy | pass | No new copy of the facade |

## 12. Required changes

- **Modify:** applications/main/subghz/helpers/subghz_txrx.c, applications/main/subghz/subghz_i.c, applications/main/subghz/subghz_last_settings.c, applications/main/subghz/scenes/subghz_scene_receiver.c, applications/system/subghz_remote/helpers/txrx/subghz_txrx.c, lib/subghz/protocols (10 encoders).
- **Introduce:** TxPolicy, shared facade module, shared device loader.
- **Refactor:** move receive policy out of scenes; move persistence behind the saved-file port.
- **Debt consciously accepted:** the 147 protocol files stay as they are; no change to hardware arbitration beyond naming an owner; the HAL mutex was not checked.
