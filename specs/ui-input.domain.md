# UI and Input Domain

> **Responsibility:** Turn button state into debounced input events, composite view ports onto the 128x64 display, provide navigation structures for apps, and provide user feedback through notifications and dialogs.
> **Confidence:** firm for gui and input; provisional for notification and dialogs (they are feedback services that could be split from the compositor).
> **Owns the motivating feature/change:** no

Notation legend: see `~/.claude/skills/DomainMap/references/diagram-and-grammar.md`.

## 1. Ubiquitous language

| Term | Kind | Meaning | Source (path) |
|---|---|---|---|
| Gui | aggregate | Compositor holding layers, canvas, input routing and lock | applications/services/gui/gui.c |
| ViewPort | entity | Drawable and input-receiving rectangle with orientation | applications/services/gui/view_port.c |
| Canvas | entity | Drawing surface over the u8g2 buffer | applications/services/gui/canvas.c |
| GuiLayer | value object | Desktop, window, status bar left or right, fullscreen | applications/services/gui/gui.h:16-27 |
| InputEvent | event | Key plus type press, release, short, long, repeat plus sequence | applications/services/input/input.h |
| ViewDispatcher / SceneManager | entity | App navigation framework | applications/services/gui/view_dispatcher.c |
| NotificationApp | aggregate | Layered LED, vibro and sound sequences | applications/services/notification/notification_app.c |
| DialogMessage | value object | Blocking popup description | applications/services/dialogs/dialogs.h |

```ebnf
(* 3a vocabulary *)
InputType = "Press" | "Release" | "Short" | "Long" | "Repeat" ;
GuiLayer  = "Desktop" | "Window" | "StatusBarLeft" | "StatusBarRight" | "Fullscreen" ;
```

Supporting library paths: lib/u8g2 (display glue) and lib/app-scened-template.

## 2. Interface & Contract Boundary Map

```mermaid
flowchart LR
    classDef aggregate fill:#ffe6cc,stroke:#d79b00,color:#000;
    classDef iface     fill:#dae8fc,stroke:#6c8ebf,color:#000;
    classDef contract  fill:#d5e8d4,stroke:#82b366,color:#000,stroke-dasharray:4 3;
    classDef event     fill:#fff2cc,stroke:#d6b656,color:#000;
    classDef external  fill:#f5f5f5,stroke:#999,color:#666;
    classDef gap       fill:#f8cecc,stroke:#b85450,color:#000,stroke-width:2px;

    subgraph UI["UI and input (boundary)"]
        AG1["«aggregate» Gui"]:::aggregate
        AG2["«aggregate» NotificationApp"]:::aggregate
        IN1(["«in» IN1 AddViewPort"]):::iface
        IN2(["«in» IN2 NotificationMessage"]):::iface
        IN3(["«in» IN3 ShowDialog"]):::iface
        OUT1(["«out» OUT1 ReadThemeSettings"]):::gap
        OUT2(["«out» OUT2 DisplayPanel"]):::iface
        EV1[/"«event» EV1 InputEvent"/]:::event
    end

    Apps["External: apps and services"]:::external
    Xtreme["External: Xtreme customization"]:::external
    Hal["External: Platform HAL"]:::external
    Poke["notification writes gui canvas internals"]:::gap

    Apps -->|calls| IN1 --> AG1
    Apps -->|calls| IN2 --> AG2
    Apps -->|calls| IN3
    AG1 --> OUT2 -->|calls| Hal
    AG1 -.->|"reads global (VIOLATION)"| OUT1 -.-> Xtreme
    AG2 -.->|"pokes contrast (VIOLATION)"| Poke -.-> AG1
    Hal -->|button irq| EV1
    EV1 -->|"subscribed by gui, notification, desktop, power, rpc"| AG1

    C1{{"C1 · key press pinned to view port"}}:::contract -.governs.-> IN1
    C2{{"C2 · layered LED values"}}:::contract -.governs.-> AG2
    C3{{"C3 · input event shape"}}:::contract -.governs.-> EV1
    C4{{"C4 · theme injected, not read (TARGET)"}}:::contract -.governs.-> OUT1
```

## 3. Grammar

```ebnf
(* 3b interfaces *)
IN1_AddViewPort       = "gui_add_view_port" , "(" , gui , "," , viewPort , "," , layer , ")" , "->" , "void" ;
IN2_NotificationMessage = "notification_message" , "(" , app , "," , sequence , ")" , "->" , "void" ;   (* async, no query side *)
IN3_ShowDialog        = "dialog_message_show" , "(" , dialogs , "," , message , ")" , "->" , DialogResult ;   (* blocking *)
OUT1_ReadThemeSettings = "xtreme_settings" , "." , themeField ;           (* today a global read in canvas.c, gui.c, menu.c *)
OUT2_DisplayPanel     = "u8g2_SendBuffer" , "(" , buffer , ")" , "->" , "void" ;

(* 3c events *)
EV1_InputEvent        = "InputEvent" , "{" , sequenceSource , sequenceCounter , key , type , "}" ;   (* synchronous pubsub, at least one subscriber blocks on a full queue *)

(* 3d contracts *)
C1 = governs IN1_AddViewPort
     requires  viewPort is not already attached
     ensures   a pressed key reaches the same view port until release
     invariant orphan short and long events are dropped ;
C2 = governs AG2_NotificationApp
     invariant internal and notification LED layers are merged, notification wins
     invariant display backlight stays on while the lock flag is set ;
C3 = governs EV1_InputEvent
     schema { key: InputKey, type: InputType, sequence: number } ;
(* TARGET: today gui reads xtreme settings directly *)
C4 = governs OUT1_ReadThemeSettings
     ensures   gui and canvas receive a theme object at construction
     ensures   no gui source includes xtreme/xtreme.h ;

(* 3e aggregates *)
AG1_Gui = Gui , { ViewPort } , Canvas , ongoingInput , lockdown ;
AG2_NotificationApp = NotificationApp , ledLayers , settings ;
```

## 4. Aggregates

### AG1 · Gui
- **Purpose:** Single compositor and input router for the screen.
- **Root / boundary:** Gui struct defined in applications/services/gui/gui_i.h and gui.c with one mutex.
- **Invariants enforced** (C1): input complementarity and pinning (gui.c:312-372); direct draw blocks draw and input; only the fullscreen layer may be vertical.
- **Invariants leaking / unguarded:** gui_i.h is included by archive, desktop, notification, rpc_gui and debug apps, so Gui and Canvas internals are public; view_port_update silently drops on a 2 ms try-lock (view_port.c:192-198).
- **Status:** aggregate

### AG2 · NotificationApp
- **Purpose:** Combine LED, vibro and sound requests from many callers.
- **Root / boundary:** notification_app.h state plus a queue and display timer.
- **Invariants enforced** (C2): layered LED values.
- **Invariants leaking / unguarded:** settings are a public struct; there is no query side; contrast is written through the gui canvas (notification_app.c:60-63).
- **Status:** aggregate

## 5. Logic placement

| Logic | Current location (path) | Verdict | Target location |
|---|---|---|---|
| Debounce and short, long, repeat detection | applications/services/input/input.c:90-130 | correct | ui-input |
| Dark mode inversion, menu style, status bar options | applications/services/gui/canvas.c:148-180, gui.c:88-300, modules/menu.c | misplaced: gui reads xtreme settings | xtreme-customization supplies a theme |
| LCD contrast write | applications/services/notification/notification_app.c:60-63 | misplaced: bypasses a gui command | ui-input gui command |
| Priority cascade for finding the enabled view port | applications/services/gui/gui.c:340-395 | duplicated: input and ascii paths | ui-input helper |
| Stealth mode check for vibro and sound | applications/services/notification/notification_app.c:162,172 | duplicated | ui-input |
| Locale | applications/services/locale/locale.c | correct but thin: RTC passthrough | platform or ui-input |

## 6. Representative flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant HAL as input service
    participant PS as Input pubsub
    participant G as Gui thread
    participant VP as ViewPort callback
    participant Cv as Canvas
    User->>HAL: button edge
    HAL->>PS: publish debounced InputEvent
    PS->>G: gui callback queues event
    G->>VP: input callback
    VP->>G: view_port_update
    G->>Cv: redraw by layer
    Cv->>Cv: canvas_commit sends buffer to display
```

- **Coupling points:** gui reads xtreme settings and assets; notification includes gui_i.h; power, desktop and rpc subscribe to the raw input topic.
- **Hidden dependencies:** gui queue put waits forever from the publisher thread; recursive view port locks; direct-draw lock is global; speaker acquire in notification is shared hardware state.

## 7. Integration & ownership

| Talks to | Mechanism (direct call / shared table / event) | Direction | Notes |
|---|---|---|---|
| Platform HAL | direct call | this→that | display SPI, GPIO, lights |
| Xtreme customization | direct read of global struct | this→that | VIOLATION in gui and canvas |
| Storage | direct call | this→that | notification settings and file browser |
| Desktop, power, rpc | event (input pubsub) | this→that | consumers outside the domain |
| All apps | direct call | that→this | view ports, dialogs, notification |

- **Data this domain OWNS:** framebuffer, view port layers, LED layer state, notification settings file.
- **Data it only READS (owned elsewhere):** xtreme settings and assets (should become injected), RTC stealth flag.

## 8. Gaps & risks

| Gap | Evidence (path) | Severity | Target remedy |
|---|---|---|---|
| gui and canvas depend on the xtreme settings global | applications/services/gui/gui.c:1,88-300; canvas.c:8,140-180 | high | Inject a theme at gui construction |
| notification pokes gui canvas internals | applications/services/notification/notification_app.c:7,60-63 | high | Add a gui contrast command |
| gui_i.h used by apps | main/archive, services/desktop, services/rpc/rpc_gui.c | med | Narrow public gui API for those cases |
| Input publish can stall on a full gui queue | applications/services/gui/gui.c:48-56 | med | Bounded put with drop counter |
| view_port_update drops silently | applications/services/gui/view_port.c:192-198 | med | Mark dirty and redraw on next tick |
| Duplicated priority cascade | applications/services/gui/gui.c:340-395 | low | Extract one helper |

## 9. Target design

N/A — the theme injection is the consumer side of the change owned by xtreme-customization.

## 10. Incremental refactor plan

1. Add a gui contrast command and switch notification to it; remove gui_i.h from notification.
2. Extract the duplicated layer-priority cascade in gui.c.
3. Introduce a theme struct passed into gui and canvas at start; keep values identical.
4. Replace direct gui_i.h includes in archive and desktop with narrow API calls.
5. Give input pubsub consumers a non-blocking path.

## 11. Transition validation

| Principle | Result | Justification |
|---|---|---|
| Reduces coupling | pass | Removes the settings global and gui_i.h reach-ins |
| Clarifies ownership | pass | Contrast becomes gui-owned |
| Reinforces a boundary | pass | Theme is an explicit port |
| Avoids spreading legacy | pass | No new global reads |

## 12. Required changes

- **Modify:** applications/services/gui/gui.c, canvas.c, modules/menu.c, modules/file_browser.c, applications/services/notification/notification_app.c.
- **Introduce:** gui contrast command, theme parameter object.
- **Refactor:** layer-priority helper; narrow gui API for desktop and archive.
- **Debt consciously accepted:** lib/app-scened-template was not analysed; locale stays a thin RTC passthrough.
