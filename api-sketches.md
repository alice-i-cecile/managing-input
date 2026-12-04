# API sketches

Realistic pseudocode for the core user-facing APIs.

## `bevy_input`: timestamps

```rust
pub struct InputTimestamp {
    // Measured from Time::<Real>
    pub time_since_startup: Duration,
    pub source: TimestampSource,
}

// Bevy only adds its own timestamps as a fallback;
// More accurate, lower-level information is preferred
pub enum TimestampSource { Device, Received, Frame, Synthetic }
```

## `bevy_input`: controls and devices

```rust
pub enum Control { 
    Button(ButtonControl),
    Throttle(ThrottleControl),
    Axis(AxisControl),
    DualAxis(DualAxisControl),
    Delta(DeltaControl)
}

pub enum ButtonControl {
    // Physical keys are useful for cases where the physical position
    // on the keyboard is most important: e.g. WASD controls,
    // as their position is approximately fixed across keyboard layouts.
    PhysicalKey(KeyCode),
    // This control kind matches the key that types this character on the current layout,
    // with modifiers (Shift) ignored.
    //
    // These can be useful for keybindings where the semantic alignment of the hotkey matters:
    // e.g. +/- for zoom, Ctrl+P for "Print"
    //
    // Many games and applications will want a mix of both physical and logical keys based on their exact use,
    // but displayed labels should always use the Latin-equivalent key labels to account for keyboard layout,
    // aligning with both major OS's and Godot.
    CharacterKey(char),        // a char rather than winit's Key (a string), so controls stay Copy
    Mouse(MouseButton),
    Gamepad(GamepadButton),
    // Used for *either* Ctrl etc.
    Modifier(ModifierKey),
    FromThrottle { control, threshold, hysteresis },
    FromAxis { control, direction, threshold },
    FromDualAxis { control, wedge_start, wedge_end },
    FromDelta { control, wedge_start, wedge_end },
    Custom(InputId),
}
pub enum ThrottleControl { Gamepad(GamepadButton), FromAxis { control, direction }, Custom(InputId) }
pub enum ModifierKey { Ctrl, Alt, Shift, Os, Shortcut }     // Shortcut: ⌘ on Apple, Ctrl elsewhere

pub struct InputMessage {
    pub control: Control,
    pub value: InputValue,
    pub device: Entity,
    pub window: Option<Entity>,
    pub timestamp: InputTimestamp
}

#[derive(Component)]
pub struct ControlState {
    buttons: ButtonInput<ButtonControl>,                // pressed, just pressed, just released
    values: HashMap<Control, InputValue>,               // analog controls
    deltas: HashMap<DeltaControl, Vec2>,                // accumulated over the update
    changed_at: HashMap<Control, InputTimestamp>,       // plus when each button was last pressed and released
    last_input: Option<InputTimestamp>,
}

// Every device is its own entity
fn read_raw_input(devices: Query<&ControlState, With<Gamepad>>, conventions: Res<InputConventions>, settings: Res<ControlSettings>) {
    for state in &devices {
        state.pressed(&ButtonControl::Gamepad(GamepadButton::South));
        state.just_pressed_buttons();                         // "press any button to join"
        state.value(&control, &settings, conventions.keyboard, was_pressed);
        state.last_input();                                   // which device is in use
    }
}

// Which player reads which devices. A player with none reads every unassigned device.
fn assigning_devices(mut devices: ResMut<DeviceMapping>, pad: Entity, keyboard: Single<Entity, With<Keyboard>>) {
    devices.assign(pad, PlayerId::ONE);
    devices.share(*keyboard, PlayerId::TWO);                   // couch co-op on one keyboard
    devices.share(*keyboard, PlayerId::THREE);
    devices.can_read(PlayerId::TWO, *keyboard);
}
```

## `bevy_input`: calibration

```rust
// Turns raw device values into honest physical intent, per device and per physical control.
#[derive(Component)]
pub struct GamepadSettings {
    pub left_stick: StickCalibration,
    pub right_stick: StickCalibration,
    pub default_axis_calibration: AxisCalibration,
    pub axis_calibration: HashMap<GamepadAxis, AxisCalibration>,
    pub default_button_calibration: ButtonCalibration,
    pub button_calibration: HashMap<GamepadButton, ButtonCalibration>,
}

// Calibration is per physical control: noise and wear differ between sticks, triggers and axes.
pub struct StickCalibration { pub center: Vec2, pub dead_zone: DeadZone, pub min_reported_change: f32 }
pub struct AxisCalibration { pub center: f32, pub dead_zone: DeadZone, pub min_reported_change: f32 }
pub struct ButtonCalibration { pub dead_zone: DeadZone, pub min_reported_change: f32 }
// min_reported_change (default 0.01): changes smaller than this aren't reported, so noise doesn't flood the event stream.
// Values downstream move in steps of at least this much; reaching zero or full is always reported.
// Sticks measure the change as a 2D distance, matching their dead zones.

// Fields are private to uphold invariant: 0 <= inner < outer <= 1
pub struct DeadZone { shape: DeadZoneShape, inner: f32, outer: f32 }
pub enum DeadZoneShape { Radial, Axial }

const AIM: DeadZone = DeadZone::radial(0.1, 0.95);            // panics if invalid: at compile time, for constants
let dead_zone = DeadZone::try_radial(inner, outer)?;           // Result<DeadZone, InvalidDeadZone>, for runtime values
dead_zone.inner(); dead_zone.outer(); dead_zone.shape();
dead_zone.set_bounds(0.15, 0.9)?;                              // the same check; both bounds at once, so they can cross
// Deserializing validates too (serde `try_from`). Reflection can still write nonsense: don't.

settings.left_stick.center = measured_position_at_rest;
gamepad.get(GamepadAxis::LeftStickX);       // value after calibration
gamepad.get_raw(GamepadAxis::LeftStickX);   // raw value as reported
```

## `bevy_input`: names and conventions

```rust
#[derive(Resource)]
pub struct InputConventions {
    pub keyboard: KeyboardPlatform,              // Apple | Windows | Generic
    pub gamepad: GamepadLabelPreference,         // Auto | Always(GamepadLabels::PlayStation)
    pub learned_keys: HashMap<KeyCode, String>,  // The string produced when each key is pressed
}

// Display impls pull from an atomic global, synced from InputConventions once per frame (including the connected family)
format!("{}", ButtonControl::from(KeyCode::KeyW));                 // "W", or "Z" if we find out that the mapping is AZERTY
control.labeled(GamepadLabels::PlayStation).to_string();           // "Cross"
control.labeled(conventions.labels_for(&gamepad));                 // prompts for a specific game pad
control.labeled(conventions.labels());                             // prompts for a generic gamepad; scanning connected gamepads
```

## `bevy_input`: routing

```rust
// InputMessage (above) offers one flat, ordered stream of everything every device did.
// Read when computing device state (ControlState), recording, networking and rebinding capture.
//
// InputEvent routes these messages, delivered to the focused/hovered entity, bubbling up to the InputRoot.
#[derive(EntityEvent)]
pub struct InputEvent {
    pub entity: Entity,          // receiving it now
    pub origin: Entity,          // first sent to
    pub message: InputMessage,
    pub routing: InputRouting,   // Focus | Pointer | Root
    pub input_root: Entity,
}

// Stopping an event claims its input, just like for picking events today.
fn on_input(mut event: On<InputEvent>) { event.propagate(false); }
```

## Defining actions

```rust
#[derive(Action)]
#[action(path = "player::jump")]                   // stable identity; ActionId is hashed from this path
struct Jump;

#[derive(Action)]
#[action(path = "player::walk", shape = DualAxis)] // Button (default) | Throttle | Axis | DualAxis | Delta
struct Walk;

#[derive(Action)]
// Derive sugar can get quite elaborate, but manual impls are still easy
#[action(
    path = "player::charge",
    context = OnFoot,                                  // every action has a context; DefaultContext is implicit
    pattern = PressPattern::Hold(Duration::from_millis(500)),
    priority = priorities::HIGH,                       // escape hatch: wins clashes regardless of chord length
    processing = InputProcessing::NONE.with_dead_zone(DeadZone::STICK),
)]
struct Charge;

// Value-holding actions can be used to group actions
#[derive(Action, Clone, Copy)]
#[action(path = "hotbar::slot", name = "Slot {}")]   // hotbar::slot::3, "Slot 3": each value is a distinct action
struct AbilitySlot(u8);

// Enums work too: one action per variant
#[derive(Action, Clone, Copy)]
#[action(path = "player::equip", name = "Equip {}")]   // player::equip::bow, "Equip Bow"
enum Equip { Sword, Bow, Staff }

fn equip(fired: On<Fired<Equip>>) {
    match fired.action() {
        Equip::Sword => ..,
        Equip::Bow => ..,
        Equip::Staff => ..
    }
}
```

## Contexts

```rust
#[derive(InputContext)]
#[context(path = "gameplay::on_foot")]
struct OnFoot;

#[derive(InputContext)]
#[context(path = "sim::ship", time = Fixed)]        // Real (default) | Virtual | Fixed
struct Ship;

#[derive(InputContext)]

// By default, contexts catch input that has been bubbled up to the InputRoot.
// You probably don't want to set the InputFocus to your player character, but they should still act!
// Contexts that `require_focus` only hears input routed to its own entity (it has focus, or is under the cursor).
// This is mostly useful for UI widgets, but operates across input devices:
// in this case, Enter should only send a chat message only while the chat box is focused, however many chat boxes exist.
#[context(path = "ui::chat", require_focus)]
struct ChatBox;
```

```rust
fn manipulating_contexts(mut actions: Single<&mut ActionState, With<Player>>) {
    actions.switch_context(Driving);           // enable one context, disable all other non-default contexts
    actions.disable_context(Driving);          // present but inactive: still absorbs matching inputs
    actions.enable_context(Swimming);          // enables a context that was previously disabled
    actions.remove_context(Driving);           // fully remove from the entity, no longer absorbs matching inputs (rare)
    actions.add_context(Swimming);             // adds a new context; rare at runtime, mostly useful for unlocks 
    actions.disable(Jump);                     // per action disabling: character controllers, grayed out abilities
    actions.require_release_all();             // held inputs must be released before they count (joining, respawning); never cancels
    actions.cancel(Jump);                      // explicit: Canceled, then ignores what's held
}
```

```rust
// In Bevy, pausing is commonly modelled using states.
//
// Pausing has a few frustrating properties WRT actions:
// it must apply to every actor, even those joining late,
// and we want to resume our previous action contexts easily.
// See complication A11 for details.
#[derive(States, Clone, Copy, PartialEq, Eq, Hash, Debug, Default)]
enum GameState { 
    #[default]
    Playing, 
    Paused
}

#[derive(InputContext)]
// This sugar allows us to attach run conditions to "when are these contexts active"
// This works by storing boxed run-condition-shaped-functions, and evaluating them in an exclusive system :3
#[context(path = "player::OnFoot", run_if = in_state(GameState::Playing))]
struct OnFoot;

#[derive(InputContext)]
// We want this context to operate when the game is paused *or* unpaused, to allow for toggling.
#[context(path = "ui::pause_menu")]
struct PauseMenu;

#[derive(Action)]
#[action(path = "ui::toggle_pause", context = PauseMenu)]
struct TogglePause;

fn toggle_pause(_: On<Fired<TogglePause>>, state: Res<State<GameState>>, mut next: ResMut<NextState<GameState>>) {
    next.set(match state.get() {
        GameState::Playing => GameState::Paused,
        GameState::Paused => GameState::Playing
    });
}
```

## Binding

```rust
fn bind_inputs(mut input_map: ResMut<InputMap>) -> Result {
    input_map
         // InputMap methods keyed by action take impl Into<ActionId> for runtime action support.
        .bind(Jump, KeyCode::Space)?                  // appends to the next free slot, for everyone
        .bind(Jump, GamepadButton::South)?
        .bind(Walk, VirtualDPad::WASD)?               // composites are bindings
        .bind(Walk, GamepadStick::Left)?
        .bind(Save, ModifierKey::Shortcut.and(KeyCode::KeyS))?   // chord
        .bind(SelectSlot(3), KeyCode::Digit4)?
        .bind_button(Interact, KeyCode::KeyE)?;       // shape checked at compile time
    input_map.register_members((0..config.slots).map(SelectSlot));   // runtime-sized groups
    Ok(())
}

// Overlapping bindings are errors: overlap is checked per owner, considering contexts that can be active together on one entity.
input_map.disjoint_contexts::<(OnFoot, Driving, Paused)>();          // contexts are compatible by default; marking as disjoint allows overlapping bindings
input_map.disjoint_contexts_by_id(plugin_contexts);                  // runtime version
match input_map.bind(Dash, KeyCode::Space) {
    Err(BindingError::Conflict(conflict)) => {                       // conflict.action, .existing, .owner, .binding
        conflict.bind_anyway(&mut input_map)?;                       // apps can choose to allow binding overlapping bindings by handling the result
    }
    Err(BindingError::ShapeMismatch { .. } | BindingError::Duplicate { .. }) => ..,
    ..
}

// Optional slot paradigm; commonly used in rebinding menus for simple UI.
// Each action's bindings (per owner) are numbered slots: what slot 0 means (primary? keyboard?) is up to the app.
pub struct Slot(pub u16);
// .rebind is the dominant API for menu-based rebinding
input_map.rebind(Jump, Owner::Shared, Slot(1), KeyCode::KeyJ)?;      // replaces slot 1
// Methods keyed by owner take impl Into<Owner>: Owner::Shared, a PlayerId, or an Option<PlayerId> (None is shared).
input_map.bindings(Jump, Owner::Shared);                             // (Slot, &BindingRow) for each bound slot
input_map.bindings(Jump, player.copied());                           // from a system's Option<&PlayerId>
input_map.unbind(Jump, PlayerId::TWO, Slot(0));                      // unbinding needs to be serialized too!
```

## Players

```rust
#[derive(Component)]
pub struct PlayerId(pub u16);                 // const Player::ONE = PlayerId(0), up to PlayerId::EIGHT

commands.spawn((Player, PlayerId::TWO, ActionState::default().with_context(OnFoot)));

input_map.bind_for(Jump, PlayerId::TWO, KeyCode::Enter)?;            // binds actions for a specific player; bind() is bind_for(.., Owner::Shared, ..)
input_map.rebind(Walk, PlayerId::TWO, Slot(0), VirtualDPad::ARROW_KEYS)?;  // seat-specific keys

input_map.reset_bindings();                          input_map.reset_bindings_for_player(PlayerId::TWO);
input_map.reset_tunables();                          input_map.reset_tunables_for_player(PlayerId::TWO);
input_map.reset_to_defaults();                       input_map.reset_to_defaults_for_player(PlayerId::TWO);
```

## Reading actions

```rust
// Actions without a context are global: they live on the InputRoot's ActionState.
fn walk(actions: Single<&ActionState, With<InputRoot>>, mut player: Single<&mut Transform, With<Player>>, time: Res<Time>) {
    let direction: Vec2 = actions.value(Walk);                         // type comes from the shape
    player.translation += (direction * SPEED * time.delta_secs()).extend(0.0);
    if actions.just_pressed(Jump) { .. }
    if actions.pressed(Charge) { .. }
    actions.just_released(Jump);
    actions.lifecycle(Charge);                                         // Inactive | Tentative | Active | Disabled
    actions.just_pressed_member::<SelectSlot>();                       // Option<SelectSlot>
    actions.status(Charge).map(ActionStatus::duration);
}

// When multiple actors are required, we can attach their contexts directly to their own action state.
// 
// This needs to be spawned in, but it avoids a second query,
// and works better for local multiplayer or bot-like behavior
commands.spawn((Player, ActionState::default().with_context(OnFoot)));
fn walk_players(players: Query<(&ActionState, &mut Transform), With<Player>>) { .. }

// Action edge events can be detected using observers, either global or entity-specific.
fn jump(fired: On<Fired<Jump>>) { fired.entity; fired.timestamp; fired.value; }
fn done(completed: On<Completed<Charge>>) { completed.duration; }
// Data from value-holding actions can be accessed in observers
fn slot(fired: On<Fired<SelectSlot>>) { let SelectSlot(n) = fired.action(); }
```

## Input processing and tunables

```rust
// Analog values pass through three layers:
// 1. device calibration (bevy_input, per device and control): the intended values, corrected from hardware defects
// 2. action processing (the game, per action): part of what the action *means*, written straight into the game's code
// 3. tunables (the player, per action): preferences and accessiblity settings, saved beside input bindings
//
// Processing is declared on the action. Order: dead zone -> axial snap -> response curve -> scale.
#[derive(Action)]
#[action(
    path = "player::aim",
    shape = DualAxis,
    processing = InputProcessing::NONE
        .with_dead_zone(DeadZone::radial(0.1, 0.95))
        .with_response_curve(ResponseCurve::Power(2.0)),   // fine control near the center, full speed at the edge
)]
struct Aim;

#[derive(Action)]
#[action(path = "player::move", shape = DualAxis,
    processing = InputProcessing::NONE.with_dead_zone(DeadZone::STICK).with_axial_snap(12.0))]   // "straight up" is easy to hold
struct Move;

input_map.set_tunables(Aim, Owner::Shared, ActionTunables {
    invert_y: true,
    sensitivity: 1.5,
    vertical_sensitivity: 0.8,
    pattern: Some(PressPattern::Toggle),             // hold -> toggle, for accessibility
    ..default()
});
actions.status(Aim)?.unprocessed_value();            // before processing, after calibration
```

## Defaults, presets, saving and migration

```rust
fn code_defined_defaults(mut input_map: ResMut<InputMap>) -> Result {
    input_map.bind(Jump, KeyCode::Space)?;                       // binding registers the action
    Ok(())
}
fn data_driven_defaults(mut input_map: ResMut<InputMap>, asset_server: Res<AssetServer>) -> Result {
    input_map.register::<Jump>().register::<Walk>();             // there are no bind() calls, so you must register each action by hand
    let preset = asset_server.load("presets/southpaw.preset.ron");
    input_map.apply_preset(preset);
    Ok(())
}

let southpaw = BindingPreset::new("southpaw")
    .bind(Walk, GamepadStick::Right)
    .bind(Look, GamepadStick::Left);
input_map.apply_preset(&southpaw);

// Saving input maps uses bevy_settings by default
// The player's bindings and tunables are persisted as a setting group
// SavedBindingsPlugin loads saved bindings/tunables in PostStartup, with player-set values overriding defaults,
// and automatically saves bindings after every change.
app.add_plugins((SettingsPlugin::new("com.example.game"), SavedBindingsPlugin::default()));

// Loading merges the player's saved choices into a map whose defaults are already set up, returning a new map.
// Loading is Result-driven and best-effort: error arms store salvaged partial input maps
match input_map.merged_from_save(&saved) {
    Ok(merged) => *input_map = merged,
    Err(LoadError::Rejected { mut salvaged, rejected }) => {
        for rejection in rejected {
            match rejection.reason {
                // An action that isn't registered (yet): mods should keep these, so they apply once the mod loads.
                RejectReason::UnknownAction => { rejection.keep_until_registered(&mut salvaged); }
                RejectReason::Conflict(conflict) => { conflict.bind_anyway(&mut salvaged)?; }   // or drop it, or ask the player
                RejectReason::Invalid(_) => {}                                                  // e.g. a stick bound to a button
            }
        }
        *input_map = *salvaged;
    }
    // `migrated` is a best-effort guess
    Err(LoadError::VersionMismatch { saved_version, migrated, rejected, .. }) => *input_map = *migrated,
}
```

## Virtual input: bots, networking, and automation

```rust
// ActionState components listen to device inputs by default
// IgnoreInput entities do not; ensuring that bots that share player actions work properly.
// Also useful for remote players in networked multiplayer!
commands.spawn((Bot, IgnoreInput, ActionState::default().with_context(OnFoot)));
actions.set_value(Walk, InputValue::DualAxis(direction));
actions.press(Jump); actions.release(Jump); actions.tap(Jump);
actions.press(Jump).at(t);   // impl Into<InputTimestamp>: coercion uses InputTimestamp::Synthetic variant

// Captures the entire action state
let snapshot = actions.snapshot();
// Computes diffs between states to serialize and send for netwokring
let diffs: Vec<ActionDiff> = last_sent.diff(&snapshot);
for diff in &diffs { remote_actions.apply_diff(diff); }

// BRP methods: actions.list, actions.state, actions.press, actions.release, actions.bindings, actions.load_bindings.
```
