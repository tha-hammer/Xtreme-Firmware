# Xtreme Customization Domain

> **Responsibility:** Own the fork's personalization layer: the persisted settings struct, asset and animation packs, name spoofing, lockscreen and desktop behaviour, and the dolphin XP and mood system.
> **Confidence:** provisional — desktop and dolphin are upstream services that the fork modified, and the settings struct mixes unrelated concerns (SPI pins, charge cap, file naming); the boundary drawn here is the fork's intent, not a clean module.
> **Owns the motivating feature/change:** yes — no feature was named in the request, so the change chosen is the highest-leverage decoupling found: replace the global XtremeSettings read by about 95 foreign lines with a read port and change event.

Notation legend: see `~/.claude/skills/DomainMap/references/diagram-and-grammar.md`.

## 1. Ubiquitous language

| Term | Kind | Meaning | Source (path) |
|---|---|---|---|
| XtremeSettings | aggregate | About 38 flat persisted fields, one global instance | lib/xtreme/xtreme.h:56-93 |
| XtremeAssets | aggregate | Active pack flags, fonts; swaps icons in place | lib/xtreme/assets.c |
| Asset pack | value object | Directory of icons, fonts and animations; NSFW flag derived from name prefix | lib/xtreme/assets.c:154 |
| Namespoof | value object | Custom device name | lib/xtreme/namespoof.c |
| Desktop | aggregate | Lockscreen, animations, autolock, keybinds | applications/services/desktop/desktop_i.h |
| DesktopSettings | entity | PIN and autolock, binary saved struct | applications/services/desktop/desktop_settings.h |
| Dolphin | aggregate | XP, level, butthurt state | applications/services/dolphin/dolphin_i.h |
| Deed | event | Action that earns XP | applications/services/dolphin/dolphin.h |

```ebnf
(* 3a vocabulary *)
Pack      = packName , icons , fonts , animations ;
Deed      = "DolphinDeed" , name ;
```

Supporting library path: lib/xtreme.

## 2. Interface & Contract Boundary Map

```mermaid
flowchart LR
    classDef aggregate fill:#ffe6cc,stroke:#d79b00,color:#000;
    classDef iface     fill:#dae8fc,stroke:#6c8ebf,color:#000;
    classDef contract  fill:#d5e8d4,stroke:#82b366,color:#000,stroke-dasharray:4 3;
    classDef event     fill:#fff2cc,stroke:#d6b656,color:#000;
    classDef external  fill:#f5f5f5,stroke:#999,color:#666;
    classDef gap       fill:#f8cecc,stroke:#b85450,color:#000,stroke-width:2px;

    subgraph XT["Xtreme customization (boundary)"]
        AG1["«aggregate» XtremeSettings"]:::aggregate
        AG2["«aggregate» AssetPack"]:::aggregate
        AG3["«aggregate» DolphinState"]:::aggregate
        IN1(["«in» IN1 LoadSettings"]):::iface
        IN2(["«in» IN2 ReadSetting TARGET"]):::iface
        IN3(["«in» IN3 ApplyAssetPack"]):::iface
        IN4(["«in» IN4 RecordDeed"]):::iface
        OUT1(["«out» OUT1 PersistSettingsFile"]):::iface
        OUT2(["«out» OUT2 RebootDevice"]):::iface
        EV1[/"«event» EV1 SettingsChanged TARGET"/]:::event
        EV2[/"«event» EV2 DesktopStatus"/]:::event
    end

    Boot["External: platform boot sequence"]:::external
    Readers["External: gui, power, hal, drivers, rpc, bad_kb, nfc, subghz"]:::external
    Storage["External: Storage"]:::external
    Power["External: Power and connectivity"]:::external
    Global["global read of xtreme_settings, about 95 foreign lines"]:::gap

    Boot -->|calls| IN1 --> AG1
    Readers -.->|"read struct directly (VIOLATION)"| Global -.-> AG1
    Readers -->|"TARGET calls"| IN2 --> AG1
    Readers -->|calls| IN4 --> AG3
    Boot -->|calls| IN3 --> AG2
    AG1 --> OUT1 -->|calls| Storage
    AG1 --> OUT2 -->|calls| Power
    AG1 --> EV1
    EV1 -->|TARGET| Readers
    AG3 --> EV2

    C1{{"C1 · typed read, no side effect (TARGET)"}}:::contract -.governs.-> IN2
    C2{{"C2 · clamped on load"}}:::contract -.governs.-> AG1
    C3{{"C3 · change notification (TARGET)"}}:::contract -.governs.-> EV1
    C4{{"C4 · pack swap is safe"}}:::contract -.governs.-> IN3
```

## 3. Grammar

```ebnf
(* 3b interfaces *)
IN1_LoadSettings    = "xtreme_settings_load" , "(" , ")" , "->" , "void" ;
(* TARGET: today consumers read the struct field directly *)
IN2_ReadSetting     = "xtreme_setting_get" , "(" , key , ")" , "->" , value ;
IN3_ApplyAssetPack  = "xtreme_assets_init" , "(" , ")" , "->" , "void" ;
IN4_RecordDeed      = "dolphin_deed" , "(" , deed , ")" , "->" , "void" ;
OUT1_PersistSettingsFile = "flipper_format_file_open_always" , "(" , format , "," , path , ")" , "->" , ( true | false ) ;
OUT2_RebootDevice   = "power_reboot" , "(" , bootMode , ")" , "->" , "void" ;

(* 3c events *)
(* TARGET: today there is no change event; consumers poll the global *)
EV1_SettingsChanged = "SettingsChanged" , "{" , key , value , requiresReboot , "}" ;
EV2_DesktopStatus   = "DesktopStatus" , "{" , locked , "}" ;

(* 3d contracts *)
(* TARGET *)
C1 = governs IN2_ReadSetting
     ensures   returns the clamped value for the key
     ensures   no hardware side effect occurs on read ;
C2 = governs AG1_XtremeSettings
     invariant enum values are clamped to their range on load
     invariant int values are clamped to their min and max on load ;
(* TARGET *)
C3 = governs EV1_SettingsChanged
     schema { key: SettingKey, value: SettingValue, requiresReboot: boolean } ;
C4 = governs IN3_ApplyAssetPack
     requires  no consumer holds an icon pointer from the old pack
     ensures   icons and fonts point to the new pack ;

(* 3e aggregates *)
AG1_XtremeSettings = XtremeSettings , { field } ;
AG2_AssetPack = XtremeAssets , packName , fonts ;
AG3_DolphinState = Dolphin , xp , level , butthurt ;
```

## 4. Aggregates

### AG1 · XtremeSettings
- **Purpose:** One persisted record of every fork option.
- **Root / boundary:** the global struct in lib/xtreme/settings.c; load is table-driven with clamps.
- **Invariants enforced** (C2): enum and numeric range on load.
- **Invariants leaking / unguarded:** any module writes a field and calls save (bad_kb_app.c:271-274); about 95 foreign lines read it, including the HAL, drivers and toolbox; no lock; load also triggers an RGB backlight side effect (settings.c:163).
- **Status:** anemic — a bare mutable global with unrelated concerns mixed in

### AG2 · AssetPack
- **Purpose:** Swap icons, fonts and animation sources.
- **Root / boundary:** lib/xtreme/assets.c mutates icon globals in place.
- **Invariants enforced** (C4): none at runtime.
- **Invariants leaking / unguarded:** free then init while the GUI renders is a possible use-after-free window (xtreme_app.c:134-142, not verified); NSFW flag derives from a name prefix.
- **Status:** fragmented — ownership of icon memory is shared with gui and desktop

### AG3 · DolphinState
- **Purpose:** Track experience and mood.
- **Root / boundary:** dolphin_state under the Dolphin service.
- **Invariants enforced:** level derived from XP.
- **Invariants leaking / unguarded:** xtreme_app writes counters and mood directly (xtreme_app.c:100-110).
- **Status:** aggregate

## 5. Logic placement

| Logic | Current location (path) | Verdict | Target location |
|---|---|---|---|
| Settings schema, defaults, clamps | lib/xtreme/settings.c:79-199 | correct | xtreme-customization |
| Animation path chosen from the pack | applications/services/desktop/animations/animation_storage.c:28-42 | correct | xtreme-customization |
| Dark mode, fonts, bar options inside gui | applications/services/gui/canvas.c:148,180 | misplaced: policy read inside gui | ui-input via injected theme |
| Battery icon and charge cap inside power | applications/services/power/power_service/power.c:19,370,489 | misplaced | power-connectivity via read port |
| RGB backlight read in the HAL | targets/f7/furi_hal/furi_hal_light.c:47 | misplaced | platform setter |
| File naming prefix inside toolbox | lib/toolbox/name_generator.c:30 | misplaced | caller passes the prefix |
| NSFW art branch | applications/main/u2f/views/u2f_view.c:35; applications/main/bad_kb/views/bad_kb_view.c:83 | duplicated in four places | asset pack lookup |
| Favorite timeout logic | applications/main/nfc/scenes/nfc_scene_emulate.c:25; applications/main/archive/helpers/favorite_timeout.c:20 | duplicated | one helper |

## 6. Representative flow

```mermaid
sequenceDiagram
    autonumber
    participant F as flipper_init
    participant S as xtreme_settings_load
    participant A as xtreme_assets_init
    participant D as Desktop
    participant G as Gui
    F->>F: migrate files, namespoof_init
    F->>S: load settings file
    S->>S: clamp fields, apply RGB backlight
    F->>A: load pack, swap icons and fonts
    F->>D: start remaining services
    D->>D: choose animation from pack directory
    G->>G: read xtreme_assets fonts while drawing
```

- **Coupling points:** the global is read by gui, power, rpc, loader, bad_kb, u2f, archive, subghz, nfc, lfrfid, toolbox, furi_hal_light.c and cc1101_ext.c; xtreme.h includes gui/canvas.h.
- **Hidden dependencies:** settings must load before every reader and only in normal boot; some changes need a reboot but no marker records which; lock state lives in three places (xtreme lockscreen fields, DesktopSettings, an RTC flag).

## 7. Integration & ownership

| Talks to | Mechanism (direct call / shared table / event) | Direction | Notes |
|---|---|---|---|
| Platform boot | direct call | that→this | load order implicit |
| UI, power, hal, drivers, apps | shared global struct | that→this | about 95 foreign lines |
| Storage | direct call | this→that | text format for xtreme, binary for desktop |
| Power | direct call | this→that | reboot after apply |
| App runtime | event subscription | that→this | desktop subscribes to loader events |

- **Data this domain OWNS:** xtreme_settings.txt, desktop settings, dolphin state, pack directories.
- **Data it only READS (owned elsewhere):** loader events, input events, RTC lock flag.

## 8. Gaps & risks

| Gap | Evidence (path) | Severity | Target remedy |
|---|---|---|---|
| Global mutable settings read in about 95 foreign places, no read port or event | applications/services/gui/gui.c; targets/f7/furi_hal/furi_hal_light.c:47 | high | Introduce read port and change event, migrate readers by layer |
| Pack swap in place while GUI renders | applications/main/xtreme_app/xtreme_app.c:134-142 | high | Swap only at a quiescent point or require reboot |
| Dolphin internals written by the settings app | applications/main/xtreme_app/xtreme_app.c:100-110 | med | Dolphin command for level and mood |
| Lock policy split across three stores | applications/services/desktop/desktop_settings.h; lib/xtreme/xtreme.h | med | One owner for lock settings |
| No metadata for which settings need reboot | applications/main/xtreme_app/xtreme_app.c | med | Declare requiresReboot per key in the schema |
| bad_kb writes global settings | applications/main/bad_kb/bad_kb_app.c:271-274 | med | Write through the write command |
| favorite timeout duplicated | applications/main/nfc/scenes/nfc_scene_emulate.c:25 | low | Shared helper |

## 9. Target design

- **Placement decision:** extend this domain. The settings owner already exists, so no new boundary is needed; it gains a narrow read port and a change event. Introducing a new domain would add a seam without removing any reader.
- **Target interfaces:** (* TARGET *) IN2 ReadSetting returns a typed, clamped value; a matching write command used by apps such as bad_kb; the load function applies hardware side effects through the platform setters instead of inside load.
- **Aggregates / services involved:** XtremeSettings becomes an aggregate with a write command that validates and saves; a settings service owns persistence and publishes the event; ThemePolicy is a small value object handed to gui at construction.
- **Events to emit / consume:** emit SettingsChanged with a requiresReboot flag (EV1); consume the boot-ready signal from the platform to run load once.

```mermaid
flowchart LR
    classDef iface fill:#dae8fc,stroke:#6c8ebf,color:#000;
    classDef event fill:#fff2cc,stroke:#d6b656,color:#000;
    classDef external fill:#f5f5f5,stroke:#999,color:#666;
    Readers["gui, power, hal, apps"]:::external
    Port(["ReadSetting port"]):::iface
    Chg[/"SettingsChanged event"/]:::event
    Svc["Settings service owns struct and file"]
    Readers -->|calls| Port --> Svc
    Svc --> Chg --> Readers
```

## 10. Incremental refactor plan

1. Add the read function and a write command next to the existing struct; keep the global.
2. Migrate readers from the lowest layer upward: furi_hal_light.c, cc1101_ext.c, name_generator.c, then gui, power, apps.
3. Add the change event and requiresReboot metadata in the schema table.
4. Move the RGB backlight application out of load into a subscriber.
5. Make the global static to settings.c once no foreign reader remains.
6. Replace dolphin field writes with a dolphin command.

## 11. Transition validation

| Principle | Result | Justification |
|---|---|---|
| Reduces coupling | pass | Foreign modules stop including xtreme.h |
| Clarifies ownership | pass | One writer path and one persistence owner |
| Reinforces a boundary | pass | The struct becomes private behind a port |
| Avoids spreading legacy | pass | New readers use the port, not the global |

## 12. Required changes

- **Modify:** lib/xtreme/settings.c, lib/xtreme/xtreme.h, targets/f7/furi_hal/furi_hal_light.c, applications/drivers/subghz/cc1101_ext/cc1101_ext.c, lib/toolbox/name_generator.c, applications/services/gui, applications/services/power/power_service/power.c, applications/main/bad_kb/bad_kb_app.c, applications/main/xtreme_app/xtreme_app.c.
- **Introduce:** read port, write command, SettingsChanged event, theme object, dolphin command.
- **Refactor:** split lock settings into one owner; move hardware side effects out of load; share the favorite-timeout helper.
- **Debt consciously accepted:** the flat 38-field struct is not split into sub-aggregates yet; text and binary file formats stay different; the about app and dolphin_state internals were not analysed.
