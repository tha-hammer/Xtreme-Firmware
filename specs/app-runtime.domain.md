# App Runtime Domain

> **Responsibility:** Register, start, lock, stop and update apps and system services, and provide the CLI and RPC control surfaces.
> **Confidence:** provisional — loader, CLI, RPC, expansion and updater are one cluster by purpose, but the loader also owns menu and file-browser UI; archive was judged a downstream customer and excluded.
> **Owns the motivating feature/change:** no

Notation legend: see `~/.claude/skills/DomainMap/references/diagram-and-grammar.md`.

## 1. Ubiquitous language

| Term | Kind | Meaning | Source (path) |
|---|---|---|---|
| Loader | aggregate | Service that runs at most one app at a time | applications/services/loader/loader.c |
| LoaderEvent | event | BeforeLoad, LoadFailed, Started, Stopped (no app identity) | applications/services/loader/loader.h:19-24 |
| FlipperApplication (FAP) | entity | Loadable external app with manifest and API check | lib/flipper_application/flipper_application.h |
| App manifest | value object | application.fam entry, turned into global tables by fbt | scripts/fbt_tools/fbt_apps.py |
| RpcSession | aggregate | One protobuf remote-control session, one at a time | applications/services/rpc/rpc.c |
| CliCommand | entity | Registered console command | applications/services/cli/cli.h |
| Expansion | entity | External UART module protocol | applications/services/expansion/expansion.h |
| Update operation | entity | Firmware self-update driven by RTC boot mode | applications/system/updater |

```ebnf
(* 3a vocabulary *)
LoaderStatus = "Ok" | "ErrorAppStarted" | "ErrorUnknownApp" | "ErrorInternal" ;
RpcOwner     = "Unknown" | "Ble" | "Usb" | "Uart" ;
```

Supporting library path: lib/flipper_application.

## 2. Interface & Contract Boundary Map

```mermaid
flowchart LR
    classDef aggregate fill:#ffe6cc,stroke:#d79b00,color:#000;
    classDef iface     fill:#dae8fc,stroke:#6c8ebf,color:#000;
    classDef contract  fill:#d5e8d4,stroke:#82b366,color:#000,stroke-dasharray:4 3;
    classDef event     fill:#fff2cc,stroke:#d6b656,color:#000;
    classDef external  fill:#f5f5f5,stroke:#999,color:#666;
    classDef gap       fill:#f8cecc,stroke:#b85450,color:#000,stroke-width:2px;

    subgraph RUNTIME["App runtime (boundary)"]
        AG1["«aggregate» Loader"]:::aggregate
        AG2["«aggregate» RpcSession"]:::aggregate
        IN1(["«in» IN1 StartApp"]):::iface
        IN2(["«in» IN2 LockLoader"]):::iface
        IN3(["«in» IN3 OpenRpcSession"]):::iface
        OUT1(["«out» OUT1 ShowDialogs"]):::gap
        OUT2(["«out» OUT2 RestoreBleProfile"]):::gap
        OUT3(["«out» OUT3 InjectInput"]):::gap
        EV1[/"«event» EV1 LoaderEvent"/]:::event
    end

    Callers["External: menu, archive, CLI, RPC clients"]:::external
    Desktop["External: Xtreme customization (desktop)"]:::external
    Power["External: Power and connectivity"]:::external
    Ui["External: UI and input"]:::external

    Callers -->|calls| IN1 --> AG1
    Callers -->|calls| IN2 --> AG1
    Callers -->|calls| IN3 --> AG2
    AG1 -.->|"shows dialogs (VIOLATION)"| OUT1 -.-> Ui
    AG2 -.->|"restores BLE profile (VIOLATION)"| OUT2 -.-> Power
    AG2 -.->|"reads canvas, publishes input (VIOLATION)"| OUT3 -.-> Ui
    AG1 --> EV1
    EV1 -->|"BeforeLoad blocks on desktop"| Desktop
    EV1 -->|"Started and Stopped"| Power

    C1{{"C1 · one app at a time"}}:::contract -.governs.-> IN1
    C2{{"C2 · lock sentinel"}}:::contract -.governs.-> AG1
    C3{{"C3 · event has no app identity"}}:::contract -.governs.-> EV1
    C4{{"C4 · typed app handoff (TARGET)"}}:::contract -.governs.-> IN3
```

## 3. Grammar

```ebnf
(* 3b interfaces *)
IN1_StartApp        = "loader_start" , "(" , loader , "," , nameOrPath , "," , args , ")" , "->" , LoaderStatus ;
IN2_LockLoader      = "loader_lock" , "(" , loader , ")" , "->" , ( true | false ) ;
IN3_OpenRpcSession  = "rpc_session_open" , "(" , rpc , "," , owner , ")" , "->" , ( RpcSession | null ) ;
OUT1_ShowDialogs    = "dialog_message_show" , "(" , dialogs , "," , message , ")" , "->" , result ;
OUT2_RestoreBleProfile = "bt_profile_restore_default" , "(" , bt , ")" , "->" , ( true | false ) ;
OUT3_InjectInput    = "furi_pubsub_publish" , "(" , inputEvents , "," , event , ")" , "->" , "void" ;

(* 3c events *)
EV1_LoaderEvent     = "LoaderEvent" , "{" , type , "}" ;      (* BeforeLoad blocks the loader thread until desktop answers *)

(* 3d contracts *)
C1 = governs IN1_StartApp
     requires  no app thread is running
     ensures   status == ErrorAppStarted when another app runs
     invariant name resolution tries aliases, internal list, Apps browser, external files in that order ;
C2 = governs AG1_Loader
     invariant locked is represented by a sentinel value in the app thread field
     invariant unlock without lock crashes ;
C3 = governs EV1_LoaderEvent
     schema { type: LoaderEventType } ;
(* TARGET: today RPC passes a raw pointer inside the args string *)
C4 = governs IN3_OpenRpcSession
     ensures   app handoff uses a typed context, not a string
     ensures   transport policy stays outside the protocol layer ;

(* 3e aggregates *)
AG1_Loader = Loader , appData , { menuApps } , pubsub ;
AG2_RpcSession = RpcSession , owner , handlers , callbacks ;
```

## 4. Aggregates

### AG1 · Loader
- **Purpose:** Guarantee a single running app and publish its lifecycle.
- **Root / boundary:** Loader struct in applications/services/loader/loader_i.h; one service thread serializes mutation.
- **Invariants enforced** (C1, C2): at most one app; unlock is guarded by furi_check.
- **Invariants leaking / unguarded:** locked and running share one field; loader_get_pubsub is documented as safe without locking; the loader owns UI (menu, Apps browser, dialogs).
- **Status:** aggregate

### AG2 · RpcSession
- **Purpose:** One remote-control conversation with registered subsystem handlers.
- **Root / boundary:** RpcSession in applications/services/rpc/rpc.c; a busy mutex allows one session.
- **Invariants enforced** (C4 target): unique handler registration by assert.
- **Invariants leaking / unguarded:** rpc_gui.c reads the gui canvas directly; the session closes BLE state on decode error.
- **Status:** aggregate

## 5. Logic placement

| Logic | Current location (path) | Verdict | Target location |
|---|---|---|---|
| Single-app policy and thread lifecycle | applications/services/loader/loader.c | correct | app-runtime |
| CLI exclusivity via loader lock | applications/services/cli/cli.c:177 | correct | app-runtime |
| Xtreme menu file migration and writing | applications/services/loader/loader.c:186-310 | misplaced: customization logic | xtreme-customization |
| Display-name aliases for RPC | applications/services/loader/loader.c:580-590 | misplaced | rpc resolver |
| Error status mapping | applications/services/rpc/rpc_app.c and loader.c:60-80 | duplicated | one mapper |
| Virtual display drawing | applications/services/rpc/rpc_gui.c:251-257 | misplaced: UI in RPC | ui-input |
| Is-an-app-running check | applications/services/desktop/desktop.c:136,506,524 | duplicated: re-derives loader state | app-runtime query |

## 6. Representative flow

```mermaid
sequenceDiagram
    autonumber
    actor Client as RPC client
    participant R as rpc_app handler
    participant L as loader thread
    participant D as desktop subscriber
    participant A as App thread
    Client->>R: AppStart
    R->>L: loader_start with RPC args string
    L->>D: publish BeforeLoad and wait
    D-->>L: animations stopped
    L->>A: allocate and start thread
    A->>L: state callback, publish Started
    A->>R: parse RPC pointer from args
    A-->>L: exit, publish Stopped
    R-->>Client: status
```

- **Coupling points:** loader.c includes gui/icon_i.h, dialogs, storage and xtreme; rpc_gui.c includes gui_i.h; rpc.c opens the BT record; rpc_app.c writes a pointer into a string that apps parse with sscanf (applications/main/subghz/subghz.c:386).
- **Hidden dependencies:** global app tables generated by fbt from application.fam; boot order from order fields; autorun runs inside the loader before its message loop.

## 7. Integration & ownership

| Talks to | Mechanism (direct call / shared table / event) | Direction | Notes |
|---|---|---|---|
| Xtreme customization (desktop) | event plus api_lock wait | this→that | BeforeLoad blocks the loader on desktop |
| Power and connectivity | event and direct call | this→that | power subscribes; rpc calls bt |
| UI and input | direct call | this→that | dialogs, icon internals, gui_i.h |
| Storage | direct call | this→that | external app lookup and menu file |
| Apps (nfc, subghz and others) | args string handoff | this→that | stringly-typed contract |

- **Data this domain OWNS:** running-app state, app tables, RPC session state, CLI command table.
- **Data it only READS (owned elsewhere):** app manifests (build time), menu file (should belong to customization), RTC boot mode.

## 8. Gaps & risks

| Gap | Evidence (path) | Severity | Target remedy |
|---|---|---|---|
| Lock sentinel overloads the running-thread field | applications/services/loader/loader.c:~558,659 | high | Separate lock flag from running state |
| Raw pointer smuggled through args string | applications/services/rpc/rpc_app.c:82-86 | high | Typed handoff through a registered context |
| BeforeLoad waits on desktop inside a pubsub callback | applications/services/desktop/desktop.c:31-45 | high | Explicit pre-launch hook with timeout |
| Loader depends on gui internals, dialogs and xtreme | applications/services/loader/loader.c:3-14 | med | Move menu, dialogs and menu file out |
| RPC handlers reach gui, bt and desktop internals | applications/services/rpc/rpc_gui.c:2; rpc.c:20,335 | med | Anti-corruption ports per subsystem |
| LoaderEvent has no app identity | applications/services/loader/loader.h:19-24 | med | Add app id to event payload |
| Three name-resolution schemes in one function | applications/services/loader/loader.c:~565 | low | Split resolver from launcher |

## 9. Target design

N/A — not the owner of the motivating change.

## 10. Incremental refactor plan

1. Add the app id to LoaderEvent payload; existing subscribers ignore it.
2. Split the locked flag from the thread pointer in loader state.
3. Move name aliasing into an RPC-side resolver.
4. Move menu file migration into the customization domain.
5. Replace the RPC args pointer with a registered typed context, keeping the old string path until apps migrate.

## 11. Transition validation

| Principle | Result | Justification |
|---|---|---|
| Reduces coupling | pass | Removes customization and RPC knowledge from the loader |
| Clarifies ownership | pass | Menu file and aliases get owners |
| Reinforces a boundary | pass | Typed handoff replaces string protocol |
| Avoids spreading legacy | pass | Old string path is kept only as a bridge |

## 12. Required changes

- **Modify:** applications/services/loader/loader.c, loader_i.h, applications/services/rpc/rpc_app.c, rpc_gui.c, rpc.c.
- **Introduce:** app id in LoaderEvent, typed app context, name resolver.
- **Refactor:** extract menu and dialogs from the loader; extract transport policy from RPC.
- **Debt consciously accepted:** crypto, settings/system and the CLI VCP internals were not analysed; the fbt generated tables stay as they are.
