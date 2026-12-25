# USB and Automation Domain

> **Responsibility:** Make the device act as a USB or BLE peripheral (keyboard, FIDO key, mass storage, serial bridge) or run user scripts against a host or pins, one USB personality at a time.
> **Confidence:** provisional — the apps share a hardware constraint (one USB configuration) and hid keycode logic rather than a common model; BadKB, U2F, mass storage, the GPIO bridge and the JS runtime are grouped by that constraint.
> **Owns the motivating feature/change:** no

Notation legend: see `~/.claude/skills/DomainMap/references/diagram-and-grammar.md`.

## 1. Ubiquitous language

| Term | Kind | Meaning | Source (path) |
|---|---|---|---|
| USB personality | entity | One active interface config: hid, u2f, cdc, mass storage | targets/furi_hal_include/furi_hal_usb.h:52 |
| BadKbScript | aggregate | Ducky script with its worker thread | applications/main/bad_kb/helpers/ducky_script_i.h:20-44 |
| BadKbApp | aggregate | Connection mode and previous USB config | applications/main/bad_kb/bad_kb_app_i.h |
| Keyboard layout | value object | 128-entry ascii to keycode table | applications/main/bad_kb/helpers/ducky_script_keycodes.c |
| U2fData | aggregate | FIDO state, keys and counter via the crypto enclave | applications/main/u2f/u2f.c:94-103 |
| JsModule | entity | Plugin module with a constructor and destructor | applications/system/js_app/js_modules.h:11-18 |
| UsbUartBridge | entity | CDC to UART bridge | applications/main/gpio/usb_uart_bridge.c:46-58 |
| ConnMode | value object | USB or Bluetooth transport | applications/main/bad_kb/bad_kb_app.c |

Supporting library paths: lib/mjs (script engine) and lib/libusb_stm32 (vendor USB driver below the HAL, not inspected).

```ebnf
(* 3a vocabulary *)
ConnMode    = "USB" | "BT" ;
Personality = "usb_hid" | "usb_hid_u2f" | "usb_cdc_single" | "usb_cdc_dual" | "usb_mass" ;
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

    subgraph UA["USB and automation (boundary)"]
        AG1["«aggregate» BadKbScript"]:::aggregate
        AG2["«aggregate, missing» UsbPersonalityOwner"]:::gap
        AG3["«aggregate» JsModules"]:::aggregate
        IN1(["«in» IN1 StartScript"]):::iface
        IN2(["«in» IN2 SetUsbConfig"]):::iface
        IN3(["«in» IN3 RequireJsModule"]):::iface
        OUT1(["«out» OUT1 BtServiceInternals"]):::gap
        OUT2(["«out» OUT2 HalHidAndGpio"]):::iface
        EV1[/"«event» EV1 HidStateChanged"/]:::event
    end

    Scenes["External: app scenes and JS scripts"]:::external
    Bt["External: Power and connectivity (bt)"]:::external
    Hal["External: Platform HAL"]:::external

    Scenes -->|calls| IN1 --> AG1
    Scenes -->|calls| IN2
    IN2 -.->|"each app saves and restores itself"| AG2
    Scenes -->|calls| IN3 --> AG3
    AG1 -.->|"includes bt_i.h, calls HAL bt (VIOLATION)"| OUT1 -.-> Bt
    AG1 --> OUT2 -->|calls| Hal
    AG3 -.->|"modules call HAL directly (VIOLATION)"| OUT2
    Hal -->|callback slot| EV1 --> AG1

    C1{{"C1 · layout fixed while running"}}:::contract -.governs.-> IN1
    C2{{"C2 · scoped acquire and restore (TARGET)"}}:::contract -.governs.-> AG2
    C3{{"C3 · module required once"}}:::contract -.governs.-> IN3
    C4{{"C4 · single subscriber slot"}}:::contract -.governs.-> EV1
```

## 3. Grammar

```ebnf
(* 3b interfaces *)
IN1_StartScript    = "bad_kb_script_start_stop" , "(" , script , ")" , "->" , "void" ;
IN2_SetUsbConfig   = "furi_hal_usb_set_config" , "(" , interface , "," , context , ")" , "->" , ( true | false ) ;
IN3_RequireJsModule = "js_module_require" , "(" , modules , "," , name , "," , nameLength , ")" , "->" , moduleData ;
OUT1_BtServiceInternals = "bt_profile_start" , "(" , bt , "," , profile , "," , config , ")" , "->" , profileBase ;
OUT2_HalHidAndGpio = "furi_hal_hid_kb_press" , "(" , keycode , ")" , "->" , ( true | false ) ;

(* 3c events *)
EV1_HidStateChanged = "furi_hal_hid_set_state_callback" , "(" , callback , "," , context , ")" ;   (* one slot per callback kind, set and cleared by hand *)

(* 3d contracts *)
C1 = governs IN1_StartScript
     requires  keyboard layout is not changed while a script runs
     ensures   connection mode was applied before the first key
     invariant previous USB config is restored on reset ;
(* TARGET: today each app restores in its own way and one bridge hard-codes the CLI config *)
C2 = governs AG2_UsbPersonalityOwner
     ensures   acquire returns the previous personality
     ensures   release restores it ;
C3 = governs IN3_RequireJsModule
     requires  module is not already installed
     ensures   module is destroyed with the interpreter ;
C4 = governs EV1_HidStateChanged
     schema { connected: boolean, context: pointer } ;

(* 3e aggregates *)
AG1_BadKbScript = BadKbScript , layout , connMode , worker ;
(* missing *) (* TARGET *) AG2_UsbPersonalityOwner = current , previous , owner ;
AG3_JsModules = JsModules , { module } ;
```

## 4. Aggregates

### AG1 · BadKbScript
- **Purpose:** Parse and run a ducky script and emit key reports over USB or BLE.
- **Root / boundary:** ducky_script.c with a worker thread; the app struct owns connection lifecycle.
- **Invariants enforced** (C1): layout cannot change while running (ducky_script.c:904).
- **Invariants leaking / unguarded:** the worker reaches the app through a back pointer; about twelve branches test the transport; a static bt_timeout global is mutated from the BT callback; a local stub for BLE LED state returns zero (ducky_script.c:108-111).
- **Status:** fragmented — script interpretation and transport are fused in one 938-line file

### AG2 · UsbPersonalityOwner
- **Purpose:** One owner for the single active USB configuration (missing).
- **Root / boundary:** none; the HAL holds one global config.
- **Invariants enforced:** none; unlock and restore are per app.
- **Invariants leaking / unguarded:** usb_uart_bridge.c:310 hard-codes the CLI config; the js_usbdisk stop path was not verified; a TODO notes the context is not restored (bad_kb_app.c:175).
- **Status:** missing

### AG3 · JsModules
- **Purpose:** Track modules loaded by a script.
- **Root / boundary:** js_modules.c dictionary plus plugin manager.
- **Invariants enforced** (C3): duplicate require rejected.
- **Invariants leaking / unguarded:** modules call the HAL directly with no permission layer (gpio, serial, usb, hid, ble beacon).
- **Status:** anemic registry with sound cleanup

## 5. Logic placement

| Logic | Current location (path) | Verdict | Target location |
|---|---|---|---|
| U2F framing, crypto and persistence split | applications/main/u2f/u2f_hid.c, u2f.c, u2f_data.c | correct | usb-automation |
| JS module descriptor and plugin loading | applications/system/js_app/js_modules.c | correct | usb-automation |
| Keycode tables | applications/main/bad_kb/helpers/ducky_script_keycodes.c and applications/system/js_app/modules/js_badusb/js_badusb.c:194 | duplicated: two tables beside the HAL ascii map | one shared table |
| Type character, ALT numpad, numlock logic | ducky_script.c:113-165 and js_badusb.c:343-366 | duplicated | HID sink |
| Mass storage USB module | applications/system/mass_storage/helpers/mass_storage_usb.c and applications/system/js_app/modules/js_usbdisk/mass_storage_usb.c | duplicated and drifted | one module |
| Restore previous USB config | u2f_hid.c:191,287; js_badusb.c:83; hid_app/hid.c:362-372; bad_kb_app.c:176 | duplicated in six places | personality owner |
| BT MAC and name defaults | applications/main/bad_kb/bad_kb_app.c:186-191 | misplaced: bt defaults in the app | power-connectivity |

## 6. Representative flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Sc as file select scene
    participant Sn as BadKbScript
    participant App as BadKbApp
    participant H as furi_hal_usb
    participant Host as USB host
    User->>Sc: pick script
    Sc->>Sn: open script, start worker thread
    Sn->>App: connection apply
    App->>H: unlock, set usb_hid config
    H-->>Sn: hid connected callback
    Sn->>Sn: read file in chunks, parse line
    Sn->>H: hid key press and release
    H->>Host: HID report
    Sn->>App: reset, restore previous config
```

- **Coupling points:** bad_kb_app.c:8 includes bt_i.h and calls HAL bluetooth functions; bad_kb reads and writes an xtreme setting (bad_kb_app.c:270-274); gpio app disables the expansion service; the USB bridge closes the CLI session.
- **Hidden dependencies:** one USB configuration at a time with no owner; furi_hal_usb_lock and unlock act as the RPC lock and every app unlocks itself; 200 ms delays on BT switch; serial control handle is the only arbiter for UART pins.

## 7. Integration & ownership

| Talks to | Mechanism (direct call / shared table / event) | Direction | Notes |
|---|---|---|---|
| Platform HAL | direct call and single-slot callbacks | this→that | usb, hid, gpio, serial, crypto |
| Power and connectivity | direct call and header include | this→that | private bt header |
| App runtime (CLI, loader) | direct call | this→that | bridge closes CLI session |
| Xtreme customization | direct read and write of global | this→that | bad_kb transport flag |
| Storage | direct call | this→that | scripts, keys |

- **Data this domain OWNS:** ducky scripts, u2f keys and counter, js plugin directory.
- **Data it only READS (owned elsewhere):** bt key files, xtreme setting for transport.

## 8. Gaps & risks

| Gap | Evidence (path) | Severity | Target remedy |
|---|---|---|---|
| No owner of the single USB configuration | applications/main/gpio/usb_uart_bridge.c:310; applications/main/bad_kb/bad_kb_app.c:175 | high | Scoped acquire and release port |
| Script interpretation fused with transport | applications/main/bad_kb/helpers/ducky_script.c:116-300 | high | HID sink port with USB and BLE adapters |
| Three keycode tables and duplicated numpad logic | ducky_script_keycodes.c; js_badusb.c:194 | high | One shared table and typing routine |
| Private bt header and direct HAL bluetooth calls | applications/main/bad_kb/bad_kb_app.c:8,142 | med | Use bt service commands |
| mass_storage_usb duplicated and drifted | applications/system/mass_storage/helpers/mass_storage_usb.c | med | One module |
| JS modules reach the HAL with no permission layer | applications/system/js_app/modules | med | Capability check per module |
| Global bt_timeout mutated across threads | applications/main/bad_kb/helpers/ducky_script.c:30,474 | med | Per-script state |
| USB state callback has no consumer | targets/furi_hal_include/furi_hal_usb.h:90 | low | Remove or adopt in the owner |

## 9. Target design

N/A — not the owner of the motivating change.

## 10. Incremental refactor plan

1. Move the keycode table and typing routine into one shared module used by BadKB and the JS module.
2. Introduce the personality owner as a thin wrapper that records and restores the previous config; adopt it in one app at a time, starting with BadKB.
3. Replace the private bt header with calls to the service and move default naming into it.
4. Diff and merge the two mass_storage_usb copies.
5. Split BadKB into a script interpreter and a HID sink with USB and BLE adapters.

## 11. Transition validation

| Principle | Result | Justification |
|---|---|---|
| Reduces coupling | pass | Removes private header use and repeated restore code |
| Clarifies ownership | pass | One owner for the USB configuration |
| Reinforces a boundary | pass | Transport sits behind a sink port |
| Avoids spreading legacy | pass | New apps use the owner, not set_config directly |

## 12. Required changes

- **Modify:** applications/main/bad_kb/bad_kb_app.c, helpers/ducky_script.c, applications/main/gpio/usb_uart_bridge.c, applications/main/u2f/u2f_hid.c, applications/system/js_app/modules/js_badusb/js_badusb.c, applications/system/hid_app/hid.c.
- **Introduce:** personality owner, HID sink port, shared keycode module.
- **Refactor:** merge duplicate mass-storage modules; remove the BLE LED stub.
- **Debt consciously accepted:** lib/libusb_stm32 was assumed to be a vendor driver and not inspected; js_badusb previous-config handling and the debug usb apps were not verified.
