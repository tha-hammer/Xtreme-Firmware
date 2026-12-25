# Power and Connectivity Domain

> **Responsibility:** Own battery, charging and shutdown policy plus the Bluetooth LE stack lifecycle, bonding keys and profile switching, together with the settings and companion apps built on them.
> **Confidence:** provisional — power and Bluetooth are two services that share a pubsub link and CPU2 sleep gating; they could be split into two domains later.
> **Owns the motivating feature/change:** no

Notation legend: see `~/.claude/skills/DomainMap/references/diagram-and-grammar.md`.

## 1. Ubiquitous language

| Term | Kind | Meaning | Source (path) |
|---|---|---|---|
| Power | aggregate | Singleton service state: PowerInfo, charge state, UI views | applications/services/power/power_service/power_i.h |
| PowerEvent | event | StopCharging, StartCharging, FullyCharged, BatteryLevelChanged | applications/services/power/power_service/power.h:21-30 |
| Bt | aggregate | BLE service state with a message queue | applications/services/bt/bt_service/bt_i.h:55-82 |
| BtStatus | value object | Unavailable, Off, Advertising, Connected | applications/services/bt/bt_service/bt.h:17-20 |
| BtSettings | entity | One flag: enabled | applications/services/bt/bt_settings.h |
| BtKeysStorage | entity | Bonding key persistence with HAL semaphore | applications/services/bt/bt_service/bt_keys_storage.c |
| Profile | entity | Serial or HID BLE profile instance | lib/ble_profile |
| Charge cap | value object | Upper charge limit applied by the fork | applications/services/power/power_service/power.c:488-500 |

```ebnf
(* 3a vocabulary *)
PowerState = "NotCharging" | "Charging" | "Charged" ;
BtStatus   = "Unavailable" | "Off" | "Advertising" | "Connected" ;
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

    subgraph PC["Power and connectivity (boundary)"]
        AG1["«aggregate» Power"]:::aggregate
        AG2["«aggregate» Bt"]:::aggregate
        AG3["«aggregate, anemic» BtSettings"]:::gap
        IN1(["«in» IN1 GetPowerInfo"]):::iface
        IN2(["«in» IN2 StartBtProfile"]):::iface
        IN3(["«in» IN3 SetBtEnabled"]):::gap
        OUT1(["«out» OUT1 SubscribeLoader"]):::gap
        OUT2(["«out» OUT2 DriveUiViews"]):::gap
        EV1[/"«event» EV1 PowerEvent"/]:::event
        EV2[/"«event» EV2 BtStatusChanged"/]:::event
    end

    Clients["External: apps, desktop, settings apps"]:::external
    Runtime["External: App runtime (loader)"]:::external
    Ui["External: UI and input"]:::external
    Xtreme["External: Xtreme customization"]:::external

    Clients -->|calls| IN1 --> AG1
    Clients -->|calls| IN2 --> AG2
    Clients -.->|"mutates bt_settings directly (VIOLATION)"| AG3
    Clients -.->|"missing command"| IN3
    AG1 --> EV1
    AG2 --> EV2
    EV1 -->|"battery level"| AG2
    AG1 -.->|"subscribes loader events (VIOLATION)"| OUT1 -.-> Runtime
    AG1 -.->|"drives views and reads settings (VIOLATION)"| OUT2 -.-> Ui
    AG1 -.->|"reads battery icon and charge cap"| Xtreme

    C1{{"C1 · profile switch order"}}:::contract -.governs.-> IN2
    C2{{"C2 · charge state change publishes"}}:::contract -.governs.-> AG1
    C3{{"C3 · single-slot status callback"}}:::contract -.governs.-> EV2
    C4{{"C4 · one command for enable (TARGET)"}}:::contract -.governs.-> IN3
```

## 3. Grammar

```ebnf
(* 3b interfaces *)
IN1_GetPowerInfo     = "power_get_info" , "(" , power , ")" , "->" , PowerInfo ;
IN2_StartBtProfile   = "bt_profile_start" , "(" , bt , "," , profile , "," , config , ")" , "->" , ( BleProfileBase | null ) ;   (* restarts CPU2, caller blocks *)
IN3_SetBtEnabled     = "bt_set_enabled" , "(" , bt , "," , enabled , ")" , "->" , "void" ;   (* TARGET, missing today *)
OUT1_SubscribeLoader = "furi_pubsub_subscribe" , "(" , loaderPubsub , "," , callback , ")" , "->" , subscription ;
OUT2_DriveUiViews    = "view_dispatcher_switch_to_view" , "(" , dispatcher , "," , viewId , ")" , "->" , "void" ;

(* 3c events *)
EV1_PowerEvent       = "PowerEvent" , "{" , type , [ batteryLevel ] , "}" ;
EV2_BtStatusChanged  = "BtStatusCallback" , "(" , status , "," , context , ")" ;   (* one callback slot, second client overwrites the first *)

(* 3d contracts *)
C1 = governs IN2_StartBtProfile
     requires  RPC over BLE is closed first
     ensures   bonding keys are reloaded before the profile changes
     invariant advertising starts only when settings are enabled ;
C2 = governs AG1_Power
     invariant charge state transitions publish an event only on change
     invariant is_charge_capped survives a poll ;
C3 = governs EV2_BtStatusChanged
     schema { status: BtStatus, context: pointer } ;
(* TARGET: today desktop and the settings app write the flag and save it themselves *)
C4 = governs IN3_SetBtEnabled
     ensures   settings are saved by the owner
     ensures   advertising state matches the flag ;

(* 3e aggregates *)
AG1_Power = Power , PowerInfo , PowerState , viewport ;
AG2_Bt = Bt , BtStatus , profile , keysStorage ;
(* anemic *) AG3_BtSettings = enabled ;
```

## 4. Aggregates

### AG1 · Power
- **Purpose:** Decide charging, battery and shutdown behaviour and publish changes.
- **Root / boundary:** Power struct in power_i.h owned by one service thread, guarded by api_mtx.
- **Invariants enforced** (C2): event published on transitions only; shutdown request raises battery low.
- **Invariants leaking / unguarded:** the struct mixes domain state with view dispatcher, battery view port and subscriptions; the charge-capped flag is written outside the mutex and the info struct is rebuilt on each poll (power.c:408-426 versus 488-500, probable bug, not run).
- **Status:** aggregate that has grown into a god struct

### AG2 · Bt
- **Purpose:** Keep BLE state consistent across profile switches and connections.
- **Root / boundary:** Bt struct mutated only on the service thread via its queue; GAP callbacks only enqueue.
- **Invariants enforced** (C1): profile switch order; keys storage uses the HAL semaphore.
- **Invariants leaking / unguarded:** bt_settings is a public field that desktop and the settings app mutate; find-my and the HID app call the HAL directly for advertising and beacons.
- **Status:** aggregate

### AG3 · BtSettings
- **Purpose:** Persist whether Bluetooth is enabled.
- **Root / boundary:** one boolean in a public field of Bt.
- **Invariants enforced:** none.
- **Invariants leaking / unguarded:** save calls are scattered; no setter exists.
- **Status:** anemic

## 5. Logic placement

| Logic | Current location (path) | Verdict | Target location |
|---|---|---|---|
| Charge state transitions and event publishing | applications/services/power/power_service/power.c:380-403 | correct | power-connectivity |
| GAP callback enqueues, state machine on the service thread | applications/services/bt/bt_service/bt.c:249-320 | correct | power-connectivity |
| Bluetooth toggle and settings save from the lock menu | applications/services/desktop/views/desktop_view_lock_menu.c:294-298 | misplaced: BT business in desktop | power-connectivity command |
| Battery icon style and charge cap from xtreme settings | applications/services/power/power_service/power.c:19,370,489 | misplaced: presentation and customization in the service | xtreme-customization |
| Foreign key file paths in forget-devices | applications/settings/bt_settings_app/scenes/bt_settings_scene_forget_dev_confirm.c:39-40 | misplaced | owners of those key files |
| Advertise-if-enabled check | applications/services/bt/bt_service/bt.c:410,482 | duplicated | one helper |
| Direct beacon and advertising HAL calls | applications/system/find_my_flipper/findmy.c:108-150; applications/system/hid_app/hid.c:407 | misplaced: bypass the service | power-connectivity |

## 6. Representative flow

```mermaid
sequenceDiagram
    autonumber
    participant HAL as furi_hal_power
    participant P as power_srv loop
    participant PS as Power pubsub
    participant B as Bt service
    participant N as Notification
    HAL->>P: charger state read each second
    P->>N: notification charging sequence
    P->>PS: publish StartCharging
    P->>PS: publish BatteryLevelChanged
    PS->>B: bt battery callback enqueues update
    B->>HAL: update battery level and power state
```

- **Coupling points:** power.c subscribes to loader events and raw input topics; power_i.h includes loader, gui and view_dispatcher; bt.c and rpc.c depend on each other.
- **Hidden dependencies:** CPU2 gating of sleep (targets/f7/furi_hal/furi_hal_power.c:171,302); service start order needs power and rpc records before bt (bt.c:165,170); findmy opens the bt record only to force ordering (findmy_startup.c:9).

## 7. Integration & ownership

| Talks to | Mechanism (direct call / shared table / event) | Direction | Notes |
|---|---|---|---|
| App runtime (loader) | event subscription | this→that | auto-shutdown arming; upward |
| App runtime (rpc) | direct call both ways | this↔that | cycle between bt and rpc |
| UI and input | direct call and event | this→that | views, raw input topic |
| Xtreme customization | direct read of global struct | this→that | battery icon and charge cap |
| Desktop and settings apps | direct field mutation | that→this | bt_settings |

- **Data this domain OWNS:** power.settings, bt.settings, bt.keys, battery state.
- **Data it only READS (owned elsewhere):** xtreme settings fields, loader events, input events.

## 8. Gaps & risks

| Gap | Evidence (path) | Severity | Target remedy |
|---|---|---|---|
| bt_settings mutated by other domains, no enable command | applications/services/desktop/views/desktop_view_lock_menu.c:111,294 | high | Add bt_set_enabled and make the field private |
| Power depends upward on loader, gui, view_dispatcher and xtreme | applications/services/power/power_service/power.c:5,19,298-345 | high | Split presentation from policy; receive app-running state through an event |
| bt and rpc depend on each other | applications/services/rpc/rpc.c:20,335 | med | Move transport recovery to a bt-side handler |
| Single-slot status callback | applications/services/bt/bt_service/bt.h:65 | med | Replace by pubsub |
| Charge-capped flag probably reset every poll | applications/services/power/power_service/power.c:408-426 | med | Verify at runtime, then keep it in service state |
| Apps bypass the service for advertising | applications/system/find_my_flipper/findmy.c:108-150 | med | Expose beacon and advertise commands |
| No low-battery event, consumers poll | applications/services/power/power_service/power.h:21-26 | low | Add an event type |

## 9. Target design

N/A — not the owner of the motivating change.

## 10. Incremental refactor plan

1. Add bt_set_enabled that saves and applies; switch desktop and the settings app to it.
2. Make the bt settings field private.
3. Replace the single-slot status callback with a pubsub, keeping the old setter as a wrapper.
4. Add a low-battery event and move consumers off polling.
5. Move the battery icon view port out of the power service.

## 11. Transition validation

| Principle | Result | Justification |
|---|---|---|
| Reduces coupling | pass | Removes direct field writes from other domains |
| Clarifies ownership | pass | Bluetooth state has one writer |
| Reinforces a boundary | pass | Public field becomes a command |
| Avoids spreading legacy | pass | New event replaces polling instead of adding callbacks |

## 12. Required changes

- **Modify:** applications/services/bt/bt_service/bt.c, bt_i.h, bt_api.c, applications/services/power/power_service/power.c, applications/services/desktop/views/desktop_view_lock_menu.c, applications/settings/bt_settings_app.
- **Introduce:** bt_set_enabled command, status pubsub, low-battery event.
- **Refactor:** extract views from the power service; route findmy and hid_app through service commands.
- **Debt consciously accepted:** the shared-radio claim between BLE and Sub-GHz was not supported by code (they share SPI and power only); settings_events publisher was not traced.
