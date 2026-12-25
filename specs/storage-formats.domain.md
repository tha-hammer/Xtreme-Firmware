# Storage and Formats Domain

> **Responsibility:** Provide file and directory access over internal flash, the SD card and the virtual mount, own SD card lifecycle, and own the flipper_format and stream helpers used to persist every app's data.
> **Confidence:** firm for applications/services/storage; provisional for lib/toolbox helpers (generic utilities mixed in with file helpers).
> **Owns the motivating feature/change:** no

Notation legend: see `~/.claude/skills/DomainMap/references/diagram-and-grammar.md`.

## 1. Ubiquitous language

| Term | Kind | Meaning | Source (path) |
|---|---|---|---|
| Storage | aggregate | Single service owning the message queue and all backends | applications/services/storage/storage_i.h |
| StorageData | entity | One backend: fs vtable, status, open-file list | applications/services/storage/storage_glue.h |
| File | entity | Client-side handle with error id and type | applications/services/storage/filesystem_api_internal.h |
| StorageType | value object | ext, int, mnt, any | applications/services/storage/storage_glue.h |
| Path alias | value object | /data and /assets resolved per calling app id | applications/services/storage/storage_processing.c:571-610 |
| StorageEvent | event | Card mount, unmount, mount error, file close, dir close | applications/services/storage/storage.h:54-67 |
| FlipperFormat | aggregate | Key-value text file over a Stream | lib/flipper_format/flipper_format.c |
| Stream | entity | File, buffered file or string stream | lib/toolbox/stream |

```ebnf
(* 3a vocabulary *)
StorageType = "ext" | "int" | "mnt" | "any" ;
Alias       = "/data" | "/assets" ;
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

    subgraph STORAGE["Storage and formats (boundary)"]
        AG1["«aggregate» Storage service"]:::aggregate
        AG2["«aggregate» FlipperFormat"]:::aggregate
        AG3["«aggregate, missing» SavedFile repository"]:::gap
        IN1(["«in» IN1 OpenFile"]):::iface
        IN2(["«in» IN2 ReadWriteFormat"]):::iface
        IN3(["«in» IN3 MountSd"]):::iface
        OUT1(["«out» OUT1 DrawSdIcon"]):::gap
        OUT2(["«out» OUT2 AccessSdHardware"]):::iface
        EV1[/"«event» EV1 StorageEvent"/]:::event
    end

    Apps["External: every app and lib"]:::external
    Gui["External: UI and input"]:::external
    Hal["External: Platform HAL"]:::external
    Dup["Radio apps duplicate load and save"]:::gap

    Apps -->|calls| IN1 --> AG1
    Apps -->|calls| IN2 --> AG2
    Apps -->|calls| IN3 --> AG1
    AG1 --> OUT2 -->|calls| Hal
    AG1 -.->|"owns a ViewPort (VIOLATION)"| OUT1 -.-> Gui
    AG1 --> EV1
    Apps -.->|"re-implement persistence"| Dup
    Dup -.-> AG3

    C1{{"C1 · one open per path"}}:::contract -.governs.-> IN1
    C2{{"C2 · stream freed with format"}}:::contract -.governs.-> AG2
    C3{{"C3 · event carries type only"}}:::contract -.governs.-> EV1
    C4{{"C4 · single saved-file port (TARGET)"}}:::contract -.governs.-> AG3
```

## 3. Grammar

```ebnf
(* 3b interfaces *)
IN1_OpenFile      = "storage_file_open" , "(" , file , "," , path , "," , accessMode , "," , openMode , ")" , "->" , ( true | false ) ;
IN2_ReadWriteFormat = "flipper_format_file_open_existing" , "(" , format , "," , path , ")" , "->" , ( true | false ) ;
IN3_MountSd       = "storage_sd_mount" , "(" , storage , ")" , "->" , FS_Error ;
OUT1_DrawSdIcon   = "view_port_alloc" , "(" , ")" , "->" , viewPort ;       (* today owned by the storage service *)
OUT2_AccessSdHardware = "furi_hal_sd_init" , "(" , ")" , "->" , status ;

(* 3c events *)
EV1_StorageEvent  = "StorageEvent" , "{" , type , "}" ;     (* CardMount, CardUnmount, CardMountError, FileClose, DirClose; no path payload *)

(* 3d contracts *)
C1 = governs IN1_OpenFile
     requires  path resolves to a backend
     ensures   FSE_ALREADY_OPEN is returned when the path is already open
     invariant every open file is tracked by its backend ;
C2 = governs AG2_FlipperFormat
     invariant flipper_format_free frees the underlying stream ;
C3 = governs EV1_StorageEvent
     schema { type: StorageEventType } ;
(* TARGET: today every radio app writes its own load and save *)
C4 = governs AG3_SavedFile
     ensures   one helper owns header, version and path rules for every saved file kind
     ensures   no app hard-codes /ext/ literals ;

(* 3e aggregates *)
AG1_Storage = Storage , { StorageData } , messageQueue ;
AG2_FlipperFormat = FlipperFormat , Stream ;
(* missing *) (* TARGET *) AG3_SavedFile = fileKind , version , path ;
```

## 4. Aggregates

### AG1 · Storage service
- **Purpose:** Serialize all filesystem operations through one thread and queue.
- **Root / boundary:** Storage struct in applications/services/storage/storage_i.h; only the service thread mutates it.
- **Invariants enforced** (C1): per-backend open-file list; alias resolution before routing.
- **Invariants leaking / unguarded:** callers must close a File even after a failed open (storage.h:84, convention only); the queue put waits forever (storage_external_api.c:17-20).
- **Status:** aggregate

### AG2 · FlipperFormat
- **Purpose:** Read and write key-value saved files.
- **Root / boundary:** lib/flipper_format/flipper_format.c wraps a Stream.
- **Invariants enforced** (C2): free releases the stream.
- **Invariants leaking / unguarded:** omitting free or close leaks; no check was made on how often apps do this.
- **Status:** aggregate

### AG3 · SavedFile repository
- **Purpose:** One place for load and save policy of saved files (missing).
- **Root / boundary:** none today; 34 files open flipper_format directly.
- **Invariants enforced:** none.
- **Invariants leaking / unguarded:** header text, version, mkdir and path rules are repeated per app.
- **Status:** missing

## 5. Logic placement

| Logic | Current location (path) | Verdict | Target location |
|---|---|---|---|
| Alias and backend routing | applications/services/storage/storage_processing.c:82,571-610 | correct | storage-formats |
| Stream and format helpers | lib/flipper_format and lib/toolbox/stream | correct | storage-formats |
| SD status icon drawing | applications/services/storage/storage.c | misplaced: UI inside the service | ui-input |
| CLI commands with md5 and power logic | applications/services/storage/storage_cli.c | misplaced: CLI inside the service | app-runtime |
| Load and save per radio app | lib/subghz/subghz_setting.c, lib/lfrfid/lfrfid_dict_file.c, applications/main/infrared/infrared_last_settings.c, applications/main/u2f/u2f_data.c | duplicated | storage-formats saved-file port |
| The extend_range.txt path literal | applications/main/xtreme_app/xtreme_app.c and applications/main/subghz/subghz_extended_freq.c | duplicated | subghz |

## 6. Representative flow

```mermaid
sequenceDiagram
    autonumber
    actor App
    participant API as storage_external_api
    participant Q as Storage message queue
    participant P as storage_processing
    participant FS as FatFS or LittleFS
    App->>API: storage_file_open
    API->>Q: put message and wait on api_lock
    Q->>P: storage_process_message
    P->>P: resolve alias, route backend, check already open
    P->>FS: open
    FS-->>P: result
    P-->>API: unlock
    API-->>App: file handle or error
```

- **Coupling points:** storage_i.h:4 includes gui; sd_notify.c opens the notification record; storage_cli.c includes cli and power; 30 lib files include storage/storage.h.
- **Hidden dependencies:** /data and /assets resolve through the calling thread's app id; queue depth is 8 and serializes every call, so a slow SD blocks all callers.

## 7. Integration & ownership

| Talks to | Mechanism (direct call / shared table / event) | Direction | Notes |
|---|---|---|---|
| Platform | direct call to furi_hal_sd and records | this→that | intended |
| Notification | direct call via record | this→that | upward dependency in sd_notify.c |
| UI and input | direct view port ownership | this→that | VIOLATION: SD icon |
| Desktop, updater, archive, move-to-sd | pubsub event | that→this | StorageEvent subscribers, type only |
| All radio apps | direct call and duplicated persistence | that→this | no shared saved-file helper |

- **Data this domain OWNS:** the filesystem backends, mount state, StorageEvent topic.
- **Data it only READS (owned elsewhere):** none; file contents belong to the writing apps.

## 8. Gaps & risks

| Gap | Evidence (path) | Severity | Target remedy |
|---|---|---|---|
| No shared saved-file layer; 34 files use flipper_format open directly | applications/main and lib (grep count) | high | Introduce one saved-file port, migrate one app per step |
| Hard-coded path literals and duplicated path | applications/main/xtreme_app/xtreme_app.c:70,290 | med | Named path constants owned by each feature |
| Service depends upward on gui, notification and cli | applications/services/storage/storage_i.h:4 | med | Move icon and CLI to their domains |
| lib depends on the service (30 files) | lib/flipper_format and others | med | Accept a Stream or file port in lib APIs |
| Single queue with infinite wait | applications/services/storage/storage_external_api.c:17-20 | med | Bounded wait variant for non-critical callers |
| Event has no payload and mixes card and file events | applications/services/storage/storage.h:54-67 | low | Separate topics or add path field |

## 9. Target design

N/A — owned by xtreme-customization for the motivating change; the saved-file port here is a follow-up described in the refactor plan.

## 10. Incremental refactor plan

1. Move the SD icon view port out of the service into the UI domain, subscribing to StorageEvent.
2. Move storage_cli.c into the CLI owner without changing commands.
3. Create the saved-file helper and migrate lfrfid and ibutton first (identical shape).
4. Migrate infrared, nfc and subghz persistence one at a time.
5. Replace the duplicated extend_range path with one constant.

## 11. Transition validation

| Principle | Result | Justification |
|---|---|---|
| Reduces coupling | pass | Removes three upward dependencies of the service |
| Clarifies ownership | pass | One owner for saved-file policy |
| Reinforces a boundary | pass | Service keeps only filesystem concerns |
| Avoids spreading legacy | pass | New code uses the port, not direct format calls |

## 12. Required changes

- **Modify:** applications/services/storage/storage.c, storage_i.h, storage_cli.c, lib/lfrfid/lfrfid_dict_file.c, lib/ibutton/ibutton_protocols.c.
- **Introduce:** saved-file port, SD icon subscriber in the UI domain.
- **Refactor:** extract persistence from radio apps; unify path constants.
- **Debt consciously accepted:** the single-queue design and the type-only event stay until measured problems appear; lib/fatfs and lib/littlefs internals were not analysed.
