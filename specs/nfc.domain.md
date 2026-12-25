# NFC Domain

> **Responsibility:** Detect, read, emulate, store and interpret 13.56 MHz NFC cards through a protocol tree of pollers and listeners, with a UI app that orchestrates them.
> **Confidence:** firm for lib/nfc; provisional for the app layer, where NfcApp mixes UI, key policy and persistence.
> **Owns the motivating feature/change:** no

Notation legend: see `~/.claude/skills/DomainMap/references/diagram-and-grammar.md`.

## 1. Ubiquitous language

| Term | Kind | Meaning | Source (path) |
|---|---|---|---|
| Nfc | aggregate | Hardware session; allocation acquires the NFC hardware | lib/nfc/nfc.c:238 |
| NfcProtocol | value object | Tree of 12 protocols with parent links | lib/nfc/protocols/nfc_protocol.c:3-30 |
| NfcPoller | entity | Reader role for one protocol | lib/nfc/nfc_poller.h:63-104 |
| NfcListener | entity | Emulation role | lib/nfc/nfc_listener.h:40-69 |
| NfcScanner | entity | Detects which protocols respond | lib/nfc/nfc_scanner.h:70-93 |
| NfcDevice | aggregate | Card data holder with load and save | lib/nfc/nfc_device.h |
| SupportedCard plugin | entity | Verify, read, parse for known card families | applications/main/nfc/plugins/supported_cards |
| Key cache | entity | Remembered Mifare Classic keys | applications/main/nfc/helpers/mf_classic_key_cache.c |
| NfcApp | aggregate | UI application state | applications/main/nfc/nfc_app_i.h:98-146 |

```ebnf
(* 3a vocabulary *)
NfcCommand = "Continue" | "Stop" ;
NfcFile    = "nfc file" , protocol , uid , protocolData ;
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

    subgraph NFC["NFC (boundary)"]
        AG1["«aggregate» NfcDevice"]:::aggregate
        AG2["«aggregate» NfcPoller"]:::aggregate
        AG3["«aggregate, god object» NfcApp"]:::gap
        IN1(["«in» IN1 StartPoller"]):::iface
        IN2(["«in» IN2 StartListener"]):::iface
        IN3(["«in» IN3 SaveDevice"]):::iface
        OUT1(["«out» OUT1 NfcHardware"]):::iface
        OUT2(["«out» OUT2 ArchiveHelpers"]):::gap
        EV1[/"«event» EV1 PollerEvent"/]:::event
    end

    Scenes["External: app scenes and RPC"]:::external
    Hal["External: Platform HAL"]:::external
    Archive["External: archive app helpers"]:::external
    Storage["External: Storage"]:::external

    Scenes -->|calls| IN1 --> AG2
    Scenes -->|calls| IN2
    Scenes -->|calls| IN3 --> AG1
    AG2 --> OUT1 -->|calls| Hal
    AG3 -.->|"includes archive helpers (VIOLATION)"| OUT2 -.-> Archive
    AG1 -->|"flipper_format"| Storage
    AG2 --> EV1
    EV1 -->|"worker thread callback"| AG3

    C1{{"C1 · one hardware owner"}}:::contract -.governs.-> IN1
    C2{{"C2 · protocol in range on save"}}:::contract -.governs.-> IN3
    C3{{"C3 · event shape and reply"}}:::contract -.governs.-> EV1
    C4{{"C4 · app state split (TARGET)"}}:::contract -.governs.-> AG3
```

## 3. Grammar

```ebnf
(* 3b interfaces *)
IN1_StartPoller   = "nfc_poller_start" , "(" , poller , "," , callback , "," , context , ")" , "->" , "void" ;
IN2_StartListener = "nfc_listener_start" , "(" , listener , "," , callback , "," , context , ")" , "->" , "void" ;
IN3_SaveDevice    = "nfc_device_save" , "(" , device , "," , path , ")" , "->" , ( true | false ) ;
OUT1_NfcHardware  = "furi_hal_nfc_acquire" , "(" , ")" , "->" , ( None | Busy ) ;
OUT2_ArchiveHelpers = "archive_helpers_ext" , "(" , ")" , "->" , "void" ;

(* 3c events *)
EV1_PollerEvent   = "NfcGenericEvent" , "{" , protocol , instance , eventData , "}" , "->" , NfcCommand ;   (* some events are request and reply, e.g. key provided *)

(* 3d contracts *)
C1 = governs IN1_StartPoller
     requires  no other Nfc instance holds the hardware
     ensures   callbacks run on the NfcWorker thread
     invariant a second allocation crashes the system ;
C2 = governs IN3_SaveDevice
     requires  protocol is in range
     ensures   the file holds header, uid and protocol data
     invariant a failed load clears the device ;
C3 = governs EV1_PollerEvent
     schema { protocol: NfcProtocol, instance: pointer, eventData: pointer } ;
(* TARGET: today scenes allocate and free pollers and scanners on the shared app struct *)
C4 = governs AG3_NfcApp
     ensures   a session object owns scanner, poller and listener lifetime
     ensures   poller callbacks never mutate UI state without a lock ;

(* 3e aggregates *)
AG1_NfcDevice = NfcDevice , protocol , protocolData , uid ;
AG2_NfcPoller = NfcPoller , protocol , state ;
(* fragmented *) AG3_NfcApp = NfcApp , { view } , poller , scanner , listener , keyCache ;
```

## 4. Aggregates

### AG1 · NfcDevice
- **Purpose:** Hold card data and its persistence, polymorphic by protocol.
- **Root / boundary:** lib/nfc/nfc_device_i.h with a per-protocol vtable.
- **Invariants enforced** (C2): protocol range assert on save; clear on load failure.
- **Invariants leaking / unguarded:** protocol data is an untyped pointer and a mutable getter exists in the internal header.
- **Status:** aggregate

### AG2 · NfcPoller
- **Purpose:** State machine for reading one protocol.
- **Root / boundary:** opaque; driven by the Nfc worker states.
- **Invariants enforced** (C1): idle-state asserts at start and stop.
- **Invariants leaking / unguarded:** none found beyond the hardware singleton.
- **Status:** aggregate

### AG3 · NfcApp
- **Purpose:** Blackboard for scenes (about 40 fields: ten views, three role handles, device, dictionary context, key cache, scratch buffers).
- **Root / boundary:** nfc_app_i.h.
- **Invariants enforced:** none; scene enter and exit discipline only.
- **Invariants leaking / unguarded:** poller callbacks mutate dictionary-attack context read by the UI thread with no lock found; save ignores its path argument (nfc_app.c:253-257, probable bug).
- **Status:** fragmented — domain policy (key cache, dictionary attack) is spread over scenes and helpers

## 5. Logic placement

| Logic | Current location (path) | Verdict | Target location |
|---|---|---|---|
| Per-protocol UI strategy table | applications/main/nfc/helpers/protocol_support/nfc_protocol_support.c:124-157 | correct | nfc |
| Card data load and save | lib/nfc/nfc_device.c:162 | correct | nfc |
| Key cache policy in a read callback | applications/main/nfc/helpers/protocol_support/mf_classic/mf_classic.c:50-94 | misplaced: policy in UI layer | lib/nfc |
| Dictionary attack state in a scene | applications/main/nfc/scenes/nfc_scene_mf_classic_dict_attack.c:60-100 | misplaced | lib/nfc |
| Key cache file I/O | applications/main/nfc/helpers/mf_classic_key_cache.c | misplaced: second persistence path in the app | storage-formats saved-file port |
| After-poller set-data sequence | mf_classic_dict_attack.c:89, update_initial.c:47, slix_unlock.c:20 | duplicated | one helper |
| Shadow file path logic | applications/main/nfc/nfc_app.c:275-330 | misplaced | nfc_device |

## 6. Representative flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant S as detect scene
    participant Sc as NfcScanner
    participant P as NfcPoller
    participant W as NfcWorker thread
    participant D as NfcDevice
    User->>S: Read
    S->>Sc: start scanner
    Sc-->>S: protocol detected
    S->>P: poller alloc and start
    W->>P: protocol events
    P-->>D: set data from poller
    P-->>S: custom event success
    S->>D: save to nfc file via flipper_format
```

- **Coupling points:** nfc_app.c:5 includes an archive helper; scenes read the xtreme favorite timeout (nfc_scene_emulate.c:25); plugins include the locale service; scenes award dolphin deeds.
- **Hidden dependencies:** allocation of Nfc acquires the single NFC hardware or crashes (nfc.c:239); the scanner allocates pollers internally so scanner and poller must not overlap; four index-keyed protocol tables must stay in enum order; plugin API version 1 is a published contract.

## 7. Integration & ownership

| Talks to | Mechanism (direct call / shared table / event) | Direction | Notes |
|---|---|---|---|
| Platform HAL | direct call | this→that | lib/nfc via furi_hal_nfc |
| Storage | direct call | this→that | flipper_format in nfc_device and key cache |
| UI and input | direct call | this→that | app layer |
| Xtreme customization | direct read of global struct | this→that | favorite timeout |
| Archive | direct include | this→that | VIOLATION |
| Plugins (supported cards) | direct call through an API table | that→this | published ABI |

- **Data this domain OWNS:** .nfc and shadow files, key cache and user dictionary files.
- **Data it only READS (owned elsewhere):** xtreme settings, locale.

## 8. Gaps & risks

| Gap | Evidence (path) | Severity | Target remedy |
|---|---|---|---|
| NfcApp god object with public role handles | applications/main/nfc/nfc_app_i.h:98-146 | high | Session object owning scanner, poller, listener |
| Poller thread mutates app state with no lock found | applications/main/nfc/scenes/nfc_scene_mf_classic_dict_attack.c:60-100 | high | Post events to the UI thread instead |
| Key cache and attack policy in the app layer | applications/main/nfc/helpers/mf_classic_key_cache.c | med | Move to lib/nfc |
| Reach-ins to archive, xtreme, locale | applications/main/nfc/nfc_app.c:5 | med | Remove includes, inject values |
| Adding a protocol edits four parallel tables | lib/nfc/protocols/nfc_device_defs.c | med | One registry row per protocol |
| Single hardware owner enforced by crash | lib/nfc/nfc.c:239 | med | Return an error instead |
| save ignores its path argument | applications/main/nfc/nfc_app.c:253-257 | low | Verify and fix |

## 9. Target design

N/A — not the owner of the motivating change.

## 10. Incremental refactor plan

1. Fix or remove the unused path parameter in nfc_save_file after confirming behaviour with a test.
2. Replace the archive helper include with a local helper.
3. Move the after-poller set-data sequence into one function.
4. Move key cache decisions into lib/nfc behind a callback-free query.
5. Introduce a session object and migrate one scene at a time.

## 11. Transition validation

| Principle | Result | Justification |
|---|---|---|
| Reduces coupling | pass | Removes sibling-app and settings reach-ins |
| Clarifies ownership | pass | Session owns role lifetimes |
| Reinforces a boundary | pass | Policy moves into lib/nfc |
| Avoids spreading legacy | pass | No new shared mutable fields on NfcApp |

## 12. Required changes

- **Modify:** applications/main/nfc/nfc_app.c, nfc_app_i.h, helpers/mf_classic_key_cache.c, helpers/protocol_support/mf_classic/mf_classic.c, scenes/nfc_scene_mf_classic_dict_attack.c.
- **Introduce:** session object, key policy module in lib/nfc.
- **Refactor:** persistence of key cache onto the saved-file port; protocol registry consolidation.
- **Debt consciously accepted:** legacy load that trial-allocates every protocol stays; direct includes of lib/nfc by path stay; lib/drivers includes in lib/nfc were not grepped.
