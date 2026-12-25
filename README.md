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
1. Open SolidCraft and go to **Preferences → Plugins**.
2. Click **Install from file…** and select `sw-style-users-ui.zip`.
3. Enable **SW-Style Users UI**. Both **SW-Style Dark** and **SW-Style Light** will appear under **Preferences → Appearance → Theme**.

### 2. Import the Settings Profile (Recommended)
1. Go to **Preferences → Settings Profiles** (or **File → Settings Profiles**).
2. Click **Import** and choose `sw-style-users-ui.profile.json`.
3. Select **SW-Style Users UI** and click **Apply**.

---

*Independent community theme and settings profile inspired by classic parametric CAD workflows; not affiliated with or endorsed by Dassault Systèmes.*
