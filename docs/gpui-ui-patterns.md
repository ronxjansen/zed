# GPUI UI Patterns: Lessons from the Zed Codebase

A comprehensive reference of patterns, idioms, and architectural lessons extracted from the Zed editor's GPUI-based UI.

---

## Table of Contents

1. [Core Architecture](#1-core-architecture)
2. [Component Design Patterns](#2-component-design-patterns)
3. [State Management](#3-state-management)
4. [Inter-View Communication](#4-inter-view-communication)
5. [Async Operations and UI Responsiveness](#5-async-operations-and-ui-responsiveness)
6. [Layout and Styling](#6-layout-and-styling)
7. [Lists, Trees, and Virtualization](#7-lists-trees-and-virtualization)
8. [Modals, Popovers, and Overlays](#8-modals-popovers-and-overlays)
9. [Actions and Keybindings](#9-actions-and-keybindings)
10. [Focus Management](#10-focus-management)
11. [Error Handling and Loading States](#11-error-handling-and-loading-states)
12. [Common Pitfalls and Solutions](#12-common-pitfalls-and-solutions)

---

## 1. Core Architecture

### The Immediate-Mode Element Tree

GPUI rebuilds the entire element tree from scratch every frame. There is no DOM diffing or widget lifecycle — `Render::render()` produces a fresh tree each time. This has profound implications:

- **Elements are ephemeral.** Don't store meaningful state in elements. Use `Entity<T>` for persistent state.
- **No mutation of the tree.** You can't add/remove children after construction. Instead, call `cx.notify()` to trigger a full re-render.
- **Each frame has three phases:** `request_layout` (compute sizing via Taffy/flexbox) → `prepaint` (compute bounds, register hitboxes) → `paint` (draw to screen).

### Two-Tier State Model

| Tier | Lifetime | Access | Example |
|------|----------|--------|---------|
| **Entity state** (`Entity<T>`) | Persists across frames | `thing.read(cx)`, `thing.update(cx, \|t, cx\| ...)` | Editor buffer, pane items |
| **Element state** (layout/prepaint) | Single frame | Passed through lifecycle phases | Computed bounds, hitboxes |

### Render vs. RenderOnce

| Trait | Ownership | Context | Use Case |
|-------|-----------|---------|----------|
| `Render` | `&mut self` | `Context<Self>` (entity access) | Stateful views backed by `Entity<T>` |
| `RenderOnce` | `self` (consumed) | `&mut App` | Stateless components constructed to be turned into elements |

`RenderOnce` types use `#[derive(IntoElement)]` so they can be passed directly as `.child()`.

---

## 2. Component Design Patterns

### Pattern: The "Like" Base Component

Zed's UI library uses a hierarchy where a flexible base component (suffixed `-Like`) provides the core behavior, and higher-level components wrap it with opinionated defaults:

```
ButtonLike (base)  →  Button, IconButton, ToggleButton, CopyButton, SplitButton
LabelLike  (base)  →  Label, HighlightedLabel, LoadingLabel
```

The base component is unconstrained; wrappers enforce consistency:

```rust
// ButtonLike exposes everything
pub struct ButtonLike { /* all fields */ }

// Button provides a simpler API, delegates to ButtonLike internally
pub struct Button {
    base: ButtonLike,
    label: SharedString,
    // ...
}
```

**When to use:** When you have a family of components that share layout/interaction but differ in styling or content slots.

### Pattern: Fluent Builder with `impl Into<Option<T>>`

Every component uses method chaining. Setters that accept optional values use `impl Into<Option<T>>`:

```rust
pub fn icon(mut self, icon: impl Into<Option<IconName>>) -> Self {
    self.icon = icon.into();
    self
}

// Can be called as:
Button::new("id", "label").icon(IconName::Check)   // Some(Check)
Button::new("id", "label").icon(None)               // Explicit None
Button::new("id", "label")                          // Default None
```

### Pattern: Semantic Enums Over Booleans

Instead of boolean flags, use enums that name each state:

```rust
// Avoid:
is_disabled: bool,
is_selected: bool,

// Prefer:
pub enum ToggleState { Unselected, Indeterminate, Selected }
pub enum ButtonStyle { Filled, Tinted(TintColor), Outlined, Subtle, Transparent }
pub enum TabPosition { First, Middle(Ordering), Last }
```

This prevents invalid state combinations and improves readability.

### Pattern: Trait Suites for Cross-Cutting Behavior

Define small, composable traits that components implement:

| Trait | Purpose | Key Method |
|-------|---------|------------|
| `Clickable` | Click handling | `on_click(handler)` |
| `Disableable` | Disabled state | `disabled(bool)` |
| `Toggleable` | Toggle on/off | `toggle_state(ToggleState)` |
| `SelectableButton` | Extends Toggleable | `selected_style(ButtonStyle)` |
| `VisibleOnHover` | Appear on hover | `visible_on_hover(group_name)` |

Components compose behavior by implementing these traits:

```rust
impl Clickable for Button { ... }
impl Disableable for Button { ... }
impl Toggleable for Button { ... }
```

### Pattern: Slot-Based Composition

Complex components define named slots instead of accepting arbitrary children:

```rust
pub struct ListItem {
    start_slot: Option<AnyElement>,      // Icon/avatar on the left
    end_slot: Option<AnyElement>,        // Badge/count on the right
    end_hover_slot: Option<AnyElement>,  // Appears only on hover
    toggle: Option<bool>,                // Disclosure triangle
    children: SmallVec<[AnyElement; 2]>, // Main content
}
```

### Pattern: Conditional Element Building

Use `.when()` and `.when_some()` from the `FluentBuilder` trait to conditionally apply modifications:

```rust
div()
    .when(is_active, |this| this.bg(colors.active_bg))
    .when_some(tooltip_text, |this, text| {
        this.tooltip(move |window, cx| Tooltip::text(text.clone()))
    })
    .when_else(is_expanded,
        |this| this.child(expanded_content),
        |this| this.child(collapsed_content),
    )
```

This avoids `if/else` blocks that break the method chain.

---

## 3. State Management

### Pattern: Entity Initialization with Subscriptions

When creating an entity, register all subscriptions upfront and store them to prevent premature drop:

```rust
pub fn new(
    workspace: WeakEntity<Workspace>,
    window: &mut Window,
    cx: &mut Context<Self>,
) -> Self {
    let focus_handle = cx.focus_handle();

    let subscriptions = vec![
        cx.on_focus(&focus_handle, window, Self::focus_in),
        cx.on_focus_out(&focus_handle, window, Self::focus_out),
        cx.observe_global_in::<SettingsStore>(window, Self::settings_changed),
        cx.subscribe(&project, Self::handle_project_event),
    ];

    Self {
        focus_handle,
        workspace,  // WeakEntity to prevent cycles
        _subscriptions: subscriptions,  // Underscore prefix: kept alive but not read
    }
}
```

**Key rules:**
- Store subscriptions in a `Vec<Subscription>` field (underscore-prefixed by convention).
- Use `WeakEntity<T>` for bidirectional references to prevent memory leaks.
- Get a weak self-reference via `cx.entity().downgrade()`.

### Pattern: Notify on State Change

Call `cx.notify()` whenever entity state changes in a way that affects rendering:

```rust
fn set_active(&mut self, active: bool, cx: &mut Context<Self>) {
    if self.active != active {
        self.active = active;
        cx.notify(); // Triggers re-render
    }
}
```

### Pattern: Deferred Updates

Use `cx.defer_in()` for work that should happen after the current update completes:

```rust
self.workspace
    .update(cx, |_, cx| {
        cx.defer_in(window, move |_, window, cx| {
            // Runs after current entity update finishes
            move_item(&pane, item_id, destination, window, cx);
        });
    })
    .ok();
```

---

## 4. Inter-View Communication

### Pattern: Event Emission and Subscription

Define events as enums, declare emission capability, and subscribe from other entities:

```rust
// 1. Define events
pub enum PaneEvent {
    ActivateItem { local: bool },
    Remove,
    Focus,
}

// 2. Declare the entity emits these events
impl EventEmitter<PaneEvent> for Pane {}

// 3. Emit from within the entity
fn focus_in(&mut self, cx: &mut Context<Self>) {
    cx.emit(PaneEvent::Focus);
}

// 4. Subscribe from another entity
let subscription = cx.subscribe(&pane, |workspace, pane, event, cx| {
    match event {
        PaneEvent::Focus => workspace.handle_pane_focused(pane, cx),
        PaneEvent::Remove => workspace.remove_pane(pane, cx),
        // ...
    }
});
```

### Pattern: DismissEvent Convention

Overlay components (modals, menus, notifications) emit `DismissEvent` to signal they should be closed. The parent subscribes and handles cleanup:

```rust
cx.subscribe(&notification, {
    let id = id.clone();
    move |workspace, _, _: &DismissEvent, cx| {
        workspace.dismiss_notification(&id, cx);
    }
}).detach();
```

### Pattern: Global Observation

Watch for global state changes (e.g., settings, theme):

```rust
cx.observe_global_in::<SettingsStore>(window, Self::settings_changed)
```

Watch for new entity creation:

```rust
cx.observe_new(|workspace: &mut Workspace, _window, _cx| {
    workspace.register_action(Editor::new_file);
}).detach();
```

---

## 5. Async Operations and UI Responsiveness

### Pattern: Foreground Spawn with Entity Update

Use `cx.spawn()` for async work that needs to update entity state:

```rust
cx.spawn(async move |this, cx| {
    let data = some_async_operation().await?;

    this.update(cx, |this, cx| {
        this.data = data;
        cx.notify();
    })?;

    Ok(())
}).detach_and_log_err(cx);
```

- `this` is `WeakEntity<Self>` — safe to hold across await points.
- `cx` is `&mut AsyncApp` — use `cx.update()` to access app state.
- `.detach_and_log_err(cx)` runs fire-and-forget while logging errors.

### Pattern: Background Work + Foreground Update

For CPU-intensive work, offload to a background thread:

```rust
cx.spawn(async move |this, cx| {
    // Heavy computation on background thread
    let result = cx.background_spawn(async move {
        expensive_computation()
    }).await;

    // Update UI on foreground thread
    this.update(cx, |this, cx| {
        this.result = result;
        cx.notify();
    })
})
```

### Pattern: Task Storage for Cancellation

Store `Task<T>` in entity fields. Dropping the field cancels the task:

```rust
struct Editor {
    // Automatically cancelled when Editor is dropped or field is reassigned
    scroll_update_task: Task<()>,
    search_task: Option<Task<()>>,
}

fn on_scroll(&mut self, cx: &mut Context<Self>) {
    // Assigning a new task cancels the previous one
    self.scroll_update_task = cx.spawn(async move |this, cx| {
        // ...
    });
}
```

### Pattern: Variable Shadowing for Clones in Async

Clone captured variables inside a scoping block to minimize the lifetime of borrowed references:

```rust
cx.spawn({
    let workspace = workspace.clone();
    let project = project.clone();
    async move |cx| {
        // workspace and project are owned here
    }
});
```

---

## 6. Layout and Styling

### Pattern: Semantic Layout Helpers

Instead of raw `div().flex().flex_row().items_center()`, use semantic helpers:

```rust
h_flex()   // = div().flex().flex_row().items_center()
v_flex()   // = div().flex().flex_col()

// Spacing groups with semantic sizing:
h_group()     // h_flex + gap_1 (4px)
h_group_sm()  // h_flex + gap_0p5 (2px)
h_group_lg()  // h_flex + gap_1p5 (6px)
v_group()     // v_flex + gap_1
```

### Pattern: Elevation System

Use named elevation levels instead of arbitrary z-indices. Each level provides background, border, and shadow:

| Level | Name | Use Case | Shadow |
|-------|------|----------|--------|
| 0 | `Background` | App background | None |
| 1 | `Surface` | Panels, tabs | None |
| 2 | `EditorSurface` | Text editors | None |
| 3 | `ElevatedSurface` | Popovers, notifications | 2-layer |
| 4 | `ModalSurface` | Modals, dialogs | 4-layer |

```rust
div()
    .elevation_2(cx)  // Applies bg, border, shadow for elevated surfaces
    .child(popover_content)
```

### Pattern: Semantic Colors

Access colors through semantic names, never raw HSLA values:

```rust
// From theme:
cx.theme().colors().text          // Primary text
cx.theme().colors().text_muted    // Secondary text
cx.theme().colors().text_accent   // Accent/link text
cx.theme().colors().element_hover // Hover background
cx.theme().status().error         // Error red
cx.theme().status().warning       // Warning yellow

// From Color enum (resolves through theme):
Color::Default.color(cx)   // → cx.theme().colors().text
Color::Muted.color(cx)     // → cx.theme().colors().text_muted
Color::Error.color(cx)     // → cx.theme().status().error
```

### Pattern: Dynamic Spacing for UI Density

Spacing adapts to three UI density modes (Compact, Default, Comfortable):

```rust
// DynamicSpacing returns different pixel values based on density setting
let padding = DynamicSpacing::Base08.rems(cx);  // 4px / 8px / 10px

div().p(padding)
```

### Pattern: Typography Scale

Use predefined text size methods rather than arbitrary font sizes:

```rust
.text_ui()      // 0.825rem (14px) — standard UI text
.text_ui_sm()   // 0.75rem  (12px) — secondary text
.text_ui_xs()   // 0.625rem (10px) — captions
.text_ui_lg()   // 1rem     (16px) — emphasized text
.text_buffer()  // User's configured editor font size
.font_buffer()  // User's configured editor font family
```

---

## 7. Lists, Trees, and Virtualization

### Pattern: UniformList for Same-Height Items

When all items have the same height, use `uniform_list` for optimal performance — it measures one item and reuses the height:

```rust
uniform_list("entries", item_count, {
    cx.processor(|this, range: Range<usize>, window, cx| {
        // Only called for visible items
        let mut items = Vec::with_capacity(range.len());
        for ix in range {
            items.push(this.render_item(ix, window, cx));
        }
        items
    })
})
.track_scroll(&self.scroll_handle)
```

### Pattern: List for Variable-Height Items

For items with different heights, use `List` backed by a `SumTree` for O(log n) height lookups:

```rust
let list_state = ListState::new(
    item_count,
    ListAlignment::Top,
    px(1000.0),  // overdraw amount
    move |ix, window, cx| render_item(ix, window, cx),
);

list(list_state)
```

### Pattern: Scroll Strategies

Use `ScrollStrategy` for programmatic scrolling:

```rust
scroll_handle.scroll_to_item(index, ScrollStrategy::Nearest);  // Minimum scroll
scroll_handle.scroll_to_item(index, ScrollStrategy::Center);    // Center in view
scroll_handle.scroll_to_item(index, ScrollStrategy::Top);       // Pin to top
```

### Pattern: Tree State as Flat List

Trees (file explorer, outline) are rendered as flat lists with indentation. Expansion state is tracked separately:

```rust
struct ProjectPanel {
    // Tree state
    unfolded_dir_ids: HashSet<ProjectEntryId>,
    // Flat rendering
    visible_entries: Vec<(WorktreeId, Vec<Entry>)>,
}

fn expand(&mut self, entry_id: ProjectEntryId, cx: &mut Context<Self>) {
    self.unfolded_dir_ids.insert(entry_id);
    self.update_visible_entries(cx);  // Rebuild flat list
    cx.notify();
}
```

### Pattern: Indent Guides as Decorations

Add visual guides to list items using the decoration system:

```rust
list.with_decoration(
    indent_guides(px(indent_size), IndentGuideColors::panel(cx))
        .with_compute_indents_fn(cx.entity(), |panel, range, _, _| {
            panel.entries[range].iter().map(|e| e.depth).collect()
        })
)
```

---

## 8. Modals, Popovers, and Overlays

### Pattern: Deferred + Anchored for Floating UI

All floating elements combine two primitives:

```rust
deferred(                              // Render after ancestors (ensures on top)
    anchored()                         // Position relative to trigger
        .anchor(Corner::TopLeft)
        .snap_to_window_with_margin(px(8.))  // Keep 8px from edges
        .child(
            div().occlude()            // Block interaction with background
                .child(menu_content)
        )
)
.with_priority(1)                      // Higher priority renders on top
```

- `deferred()` delays painting until all ancestor elements are painted.
- `anchored()` positions the element relative to a specific point or corner.
- `.snap_to_window_with_margin()` prevents the element from overflowing the window.
- `.occlude()` prevents mouse events from reaching elements underneath.

### Pattern: Modal Lifecycle

The workspace manages a single active modal with focus capture and restoration:

```rust
// Show modal
fn show_modal<V: ModalView>(&mut self, window, cx, build_view) {
    let previous_focus = window.focused(cx);  // Capture current focus
    let modal = cx.new(|cx| build_view(window, cx));

    // Subscribe to dismiss
    cx.subscribe(&modal, |this, _, _: &DismissEvent, window, cx| {
        this.hide_modal(window, cx);
    });

    // Focus the modal
    window.focus(&modal.focus_handle(cx), cx);
    self.active_modal = Some(ActiveModal { modal, previous_focus });
}

// Hide modal
fn hide_modal(&mut self, window, cx) {
    if let Some(modal) = self.active_modal.take() {
        // Restore previous focus
        if let Some(focus) = modal.previous_focus {
            window.focus(&focus, cx);
        }
    }
}
```

### Pattern: Dismissal Guards

Modals can prevent dismissal (e.g., unsaved changes):

```rust
impl ModalView for SaveDialog {
    fn on_before_dismiss(&mut self, window, cx) -> DismissDecision {
        if self.has_unsaved_changes {
            DismissDecision::Pending  // Block dismissal
        } else {
            DismissDecision::Dismiss(true)
        }
    }
}
```

### Pattern: PopoverMenu Trigger + Menu

A common pattern pairs a trigger element with a floating menu:

```rust
PopoverMenu::new("settings-menu")
    .trigger(
        IconButton::new("trigger", IconName::Settings)
    )
    .menu(move |window, cx| {
        Some(cx.new(|cx| build_context_menu(window, cx)))
    })
    .anchor(Corner::TopRight)
    .attach(Corner::BottomRight)
```

Focus is deferred to the next frame because the menu doesn't exist in the dispatch tree until after layout.

### Pattern: Submenu Safety Zones

Context menus with submenus use a "safety zone" — a padded region around the submenu that prevents accidental closure when the mouse moves diagonally from parent item to submenu:

```rust
// 50px padding around submenu bounds
fn padded_submenu_bounds(&self) -> Option<Bounds<Pixels>> {
    self.submenu_bounds.map(|b| b.extend(px(50.)))
}

// Don't close if mouse is in safety zone
.on_hover(cx.listener(move |this, hovered, window, cx| {
    if !hovered {
        let mouse_in_zone = this.padded_submenu_bounds()
            .is_some_and(|b| b.contains(&window.mouse_position()));
        if !mouse_in_zone {
            this.close_submenu(cx);
        }
    }
}))
```

### Pattern: Blur Timing for Menu Transitions

When focus shifts between menu and submenu, a brief blur occurs. Prevent premature dismissal:

```rust
// Ignore blur events for 150ms during transitions
self.ignore_blur_until = Some(Instant::now() + Duration::from_millis(150));
```

### Pattern: Picker Architecture (Search + List)

The `Picker` combines a search editor with a virtualized list, delegating rendering and matching to a `PickerDelegate`:

```rust
trait PickerDelegate {
    fn match_count(&self) -> usize;
    fn selected_index(&self) -> usize;
    fn set_selected_index(&mut self, ix: usize, window, cx);
    fn render_match(&self, ix: usize, selected: bool, window, cx) -> Option<impl IntoElement>;
    fn confirm(&mut self, secondary: bool, window, cx);
    fn dismissed(&mut self, window, cx);

    // Async matching
    fn update_matches(&mut self, query: String, window, cx) -> Task<()>;
}
```

---

## 9. Actions and Keybindings

### Pattern: Action Definition

Simple actions (no data):
```rust
actions!(editor, [MoveUp, MoveDown, SelectAll, Undo, Redo]);
```

Actions with parameters:
```rust
#[derive(Clone, PartialEq, Deserialize, JsonSchema, Action)]
#[action(namespace = editor)]
pub struct SelectNext {
    pub replace_newest: bool,
}
```

### Pattern: Keybinding with Context Predicates

Keybindings are conditional on the focused element's key context:

```rust
KeyBinding::new("cmd-z", Undo, Some("Editor"))            // Only in editor
KeyBinding::new("cmd-k left", SplitLeft, Some("Pane"))     // Multi-key sequence
KeyBinding::new("j", MoveDown, Some("vim_mode == normal")) // Vim normal mode
```

Context predicates support a full DSL:
- `"Editor"` — identifier present in context
- `"vim_mode == normal"` — key-value match
- `"Editor && !vim_mode"` — boolean logic
- `"Workspace > Pane > Editor"` — hierarchy matching

### Pattern: Action Handler Registration

On elements (render-time):
```rust
div()
    .key_context("Editor")
    .track_focus(&self.focus_handle)
    .on_action(cx.listener(Self::move_up))
    .on_action(cx.listener(Self::move_down))
```

On workspace (global):
```rust
workspace.register_action(|workspace, _: &TogglePalette, window, cx| {
    CommandPalette::toggle(workspace, window, cx);
});
```

### Pattern: Action Dispatch Flow

1. **Capture phase** (root → focused): Global capture listeners, then window listeners
2. **Bubble phase** (focused → root): Element listeners, then global listeners

Handlers stop propagation by default. To let the event continue bubbling:
```rust
cx.propagate(); // Allow parent elements to also handle this action
```

---

## 10. Focus Management

### Pattern: Focus Handle Lifecycle

Create, track, and use focus handles:

```rust
struct MyView {
    focus_handle: FocusHandle,
}

impl MyView {
    fn new(cx: &mut Context<Self>) -> Self {
        Self {
            focus_handle: cx.focus_handle(),
        }
    }
}

impl Render for MyView {
    fn render(&mut self, window, cx) -> impl IntoElement {
        div()
            .track_focus(&self.focus_handle)  // Bind focus to this element
            .child(/* ... */)
    }
}

impl Focusable for MyView {
    fn focus_handle(&self, _cx: &App) -> FocusHandle {
        self.focus_handle.clone()
    }
}
```

### Pattern: Remember and Restore Child Focus

When a container (like a pane) is refocused, restore focus to the child that previously had it:

```rust
struct Pane {
    last_focus_by_item: HashMap<EntityId, WeakFocusHandle>,
}

fn focus_in(&mut self, window: &mut Window, cx: &mut Context<Self>) {
    if self.focus_handle.is_focused(window) {
        // Pane itself was focused — redirect to last-focused child
        if let Some(weak) = self.last_focus_by_item.get(&active_item_id) {
            if let Some(handle) = weak.upgrade() {
                handle.focus(window, cx);
                return;
            }
        }
        // Fallback: focus the active item
        active_item.focus_handle(cx).focus(window, cx);
    }
}
```

### Pattern: Focus Queries

```rust
focus_handle.is_focused(window)             // This exact element has focus
focus_handle.contains_focused(window, cx)   // This element or a descendant has focus
window.focused(cx)                          // Get the currently focused handle
```

---

## 11. Error Handling and Loading States

### Pattern: Error Display Through Notifications

Show errors in the workspace notification area:

```rust
// Simple error
workspace.show_error(&anyhow!("Connection failed"), cx);

// Rich error notification
workspace.show_notification(notification_id, cx, |cx| {
    cx.new(|cx| {
        MessageNotification::new("Operation failed", cx)
            .primary_message("Retry")
            .primary_on_click(|window, cx| { /* retry logic */ })
    })
});
```

### Pattern: ResultExt for Ergonomic Error Handling

```rust
// Log error and return Option
let value = fallible_operation().log_err();

// Show error in workspace and return Option
let value = fallible_operation().notify_err(workspace, cx);

// Detach task and log errors
cx.spawn(async move |cx| {
    risky_operation().await
}).detach_and_log_err(cx);
```

### Pattern: Auto-Dismissing Notifications

```rust
workspace.show_toast(
    Toast::new(id, "File saved")
        .autohide(),  // Disappears after default timeout
    cx,
);

// Custom timeout
workspace.show_notification_with_timeout(id, 5000, cx, |cx| {
    // notification builder
});
```

### Pattern: Loading Indicators

Use `SpinnerLabel` or `LoadingLabel` for animated loading states:

```rust
// Animated dots spinner
SpinnerLabel::new(SpinnerVariant::Dots)

// Progressive text reveal: "Loading" → "Loading." → "Loading.."
LoadingLabel::new("Loading", cx)
```

### Pattern: Never Silently Discard Errors

From the codebase guidelines — always handle errors explicitly:

```rust
// BAD: silent discard
let _ = client.request(...).await;

// GOOD: propagate
client.request(...).await?;

// GOOD: log
client.request(...).await.log_err();

// GOOD: explicit handling
match client.request(...).await {
    Ok(response) => process(response),
    Err(err) => show_error(err, cx),
}
```

---

## 12. Common Pitfalls and Solutions

### Pitfall: Updating an Entity While It's Being Updated

GPUI panics if you try to `update()` an entity that's already in an `update()` call. Solutions:

1. **Use `cx.defer_in()`** to schedule the inner update after the outer one completes.
2. **Use `cx.emit()`** to communicate and let the subscriber update.
3. **Restructure** so one entity doesn't need to modify another mid-update.

### Pitfall: Dropped Tasks Cancel Silently

If you spawn a task but don't store or detach it, the work is cancelled:

```rust
// BAD: task is immediately dropped
cx.spawn(async move |cx| { /* never runs */ });

// GOOD: detach for fire-and-forget
cx.spawn(async move |cx| { /* runs */ }).detach();

// GOOD: store for managed lifetime
self.task = cx.spawn(async move |cx| { /* runs until reassigned/dropped */ });
```

### Pitfall: Focus Timing with Overlays

Menus and popovers are rendered with `deferred()`, so their focus handles don't exist in the dispatch tree during the current frame. Focus must be deferred:

```rust
window.on_next_frame(move |window, _cx| {
    window.on_next_frame(move |window, cx| {
        window.focus(&menu_focus_handle, cx);  // Now the menu exists
    });
});
```

### Pitfall: Memory Leaks from Circular Entity References

If entity A holds `Entity<B>` and B holds `Entity<A>`, neither is ever dropped. Use `WeakEntity` for at least one direction:

```rust
struct Panel {
    workspace: WeakEntity<Workspace>,  // Weak — prevents cycle
}
```

### Pitfall: Forgetting `cx.notify()`

State changes don't trigger re-renders automatically. If you update a field but forget `cx.notify()`, the UI won't reflect the change until something else triggers a render.

### Pitfall: Using `smol::Timer` in Tests

In GPUI tests, prefer GPUI's executor timer:

```rust
// BAD: not tracked by GPUI scheduler
smol::Timer::after(Duration::from_millis(100)).await;

// GOOD: works with run_until_parked()
cx.background_executor().timer(Duration::from_millis(100)).await;
```

---

## Quick Reference: Common Method Chains

```rust
// Horizontal layout with centered children
h_flex().gap_2().children(items)

// Vertical layout with padding
v_flex().p_2().gap_1().children(items)

// Clickable element with hover
div()
    .cursor_pointer()
    .hover(|style| style.bg(cx.theme().colors().element_hover))
    .on_click(cx.listener(|this, _event, window, cx| { /* ... */ }))

// Elevated popover
div()
    .elevation_2(cx)
    .py_1()
    .px_2()
    .child(content)

// Truncated text with tooltip
div()
    .overflow_hidden()
    .child(Label::new(text.clone()).size(LabelSize::Small))
    .tooltip(move |window, cx| Tooltip::text(text.clone()))

// Action-bound element
div()
    .key_context("MyComponent")
    .track_focus(&self.focus_handle)
    .on_action(cx.listener(Self::handle_action))
```
