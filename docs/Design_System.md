# Sync_: Design System & UI Patterns (v2.0)

- **Status:** Finalized for V4 Foundation Integration
- **Ecosystem:** The "_" Suite (Strm_, Q_, Sync_)

---

## Core UI Patterns

### 1. Personnel & Brief Cards
Sync_ adopts the full **V4 Card system**.
- **Visuals:** `bg-transparent` with border-defined definition.
- **Palette:** V3/V4 richer palette (Light: Blue-tinted | Dark: Warm-orange primary).
- **Padding:** Header: `p-2`. Content: `p-2 pt-0`.
- **Behavior:** Titles must use `break-words`.

### 2. Personnel Inline Editor
- **Interaction:** Text transforms to borderless/transparent input on click. Auto-selects all text on focus.
- **Save Logic:** `mousedown` listener for auto-save on "click-away." 
- **State:** "Pulse" animation indicates active agent writing.

### 3. The "Link-up" (Minimalist Ingest)
- **Appearance:** Borderless and transparent.
- **Iconography:** Adjacent to a `link` symbol.
- **Action:** Primary action is an icon-only button in the top-right of the container.

### 4. Icon & Tone Flow (`IconColorPicker`)
- **Trigger:** `h-10 w-12` ghost button.
- **Mechanism:** `w-80` popover. Includes `CompactSearchInput` and `react-colorful` HSL picker.
- **Sync:** Changes apply instantly to agent identity and Privacy Shield alpha-channel.

### 5. Flow-State Preferences Row
- **Requirement:** Every button MUST use the V4 `Tooltip` wrapper.
- **Modifier Reset:** `Shift/Cmd + Click` resets agent to "Local Default" engine.

### 6. The "Brief" Action Dialog
- **Pattern:** `CompactActionDialog` (No footer).
- **Controls:** Icon-only action buttons in top-right.
- **Safety:** `onPointerDownCapture` enabled on DialogContent.

---

## Visual & Theming Elements

### 1. The Interaction Engine (`.font-emphasis`)
Sync_ utilizes a weight-based system via CSS variables.
- **Low Weight (100 to 400):** Hovering over Agent names/titles increases weight.
- **High Weight (Bold):** Hovering over destructive actions changes color to `--primary` (HSL).
- **Global Icons:** `GoogleSymbol` reads `--global-icon-weight` from `:root`.

### 2. Subtle Visual Cues
- **The "Flow-Line":** `.lunch-break-pattern` diagonal stripe utility for **Peak Flow** status.
- **Privacy Shield Overlay:** 16px `GoogleSymbol` overlay on Personnel icons.
  - **Green (`--success`):** 100% Local.
  - **Blue (`--primary`):** Cloud-assisted.
- **MFA Pulse:** Rhythmic opacity animation on "Link-up" field during login challenges.

---

## Technical Guardrails

### 1. CSS Variable Application
`UserProvider` must apply these at runtime:
- `--primary`: HSL string (e.g., `210 70% 50%`).
- `--global-icon-weight`: From user `fontWeight`.
- `--global-icon-grade`: From user `iconGrade`.

### 2. Memory & Privacy
- **RAM Shredding:** Nullify all local transcript state references on session close.
- **Vault Encryption:** AES-256 for local persistence in `/vault` directory.

### 3. ID Convention
- **Format:** `sync-sort:${type}-${id}` (String literals for cross-app compatibility).