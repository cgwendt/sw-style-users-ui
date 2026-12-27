# SW-Style Users UI

![SW-Style Dark](screenshots/sw-dark.png)

A familiar, technical look-and-feel starter pack for engineers coming to SolidCraft from SolidWorks.

## What's Included

1. **Theme Plugin (`sw-style-users-ui.zip`)**
   - **SW-Style Dark** — Cool graphite/charcoal panels, sharp 2–4 px corners, classic blue accents, and a dark studio slate viewport gradient.
   - **SW-Style Light** — Classic silver-gray chrome with a pale blue-gray 3-point-faded-style viewport gradient.
   - Pure static `themes@0.1` plugin (no executable WebAssembly code, zero permissions required).
2. **Companion Settings Profile (`sw-style-users-ui.profile.json`)**
   - SolidWorks navigation & keyboard profile (`nav: "solidworks"`, `keyboard_profile: "solidworks"`, reversed scroll-to-zoom)
   - Feature-tree-style browser (`history_in_browser`, sketches nested under features, indent guides, origin & bodies in tree)
   - Compact top navigation bar, bottom-left axes navigator, confirm corner, quick measure, mouse gestures enabled, top dialog buttons, status bar, and sketch state marks
   - Clean viewport workspace (AI assistant pane closed by default; Discord/Donate toolbar buttons hidden)
   - Pre-wired to select **SW-Style Dark** (default/night) and **SW-Style Light** (day) without touching your default units

![SW-Style Light](screenshots/sw-light.png)

## Installation

### 1. Install the Theme Plugin
- **From SolidCraft Workshop (easiest):** Click **Install** on the Workshop listing—SolidCraft downloads and extracts `sw-style-users-ui.zip` automatically.
- **Manual install:** Open SolidCraft, go to **Preferences → Plugins**, click **Install from file…**, and select `sw-style-users-ui.zip` from the [latest GitHub Release](https://github.com/cgwendt/sw-style-users-ui/releases/latest).

Once enabled, **SW-Style Dark** and **SW-Style Light** appear under **Preferences → Appearance → Theme**.

### 2. Import the Settings Profile (Recommended)
SolidCraft plugins only install themes automatically—settings profiles are imported separately. You can grab `sw-style-users-ui.profile.json` in either of two ways:

- **Direct download:** [Download `sw-style-users-ui.profile.json`](https://raw.githubusercontent.com/cgwendt/sw-style-users-ui/main/sw-style-users-ui.profile.json) (right-click → *Save link as…*, or download it from the [latest GitHub Release](https://github.com/cgwendt/sw-style-users-ui/releases/latest)).
- **Already bundled inside the installed plugin folder:**
  - **Linux:** `~/.local/share/solidcraft/plugins/sw-style-users-ui/sw-style-users-ui.profile.json`
  - **macOS:** `~/Library/Application Support/solidcraft/plugins/sw-style-users-ui/sw-style-users-ui.profile.json`
  - **Windows:** `%APPDATA%\solidcraft\plugins\sw-style-users-ui\sw-style-users-ui.profile.json`

Then in SolidCraft:
1. Go to **Preferences → General → Settings profiles** (or **File → Settings Profiles**).
2. Click **Import** and choose `sw-style-users-ui.profile.json`.
3. Select **SW-Style Users UI** and click **Apply**.

---

*Independent community theme and settings profile inspired by classic parametric CAD workflows; not affiliated with or endorsed by Dassault Systèmes.*
