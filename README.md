# Se7enverse Developer Toolkit — v0.2.1

An open-source game development toolkit for indie developers. Runs entirely in your browser; no server, no cloud sync.

## Data Management (v0.2.1)
Open **Settings** in the navigation (or the Data safety card on the dashboard).
- **Download full backup:** one JSON file with characters, quests, locations, assets, activity and projects.
- **Restore from file** or **pasted text:** the file is validated first (format marker, version, lists, entries). Invalid files change nothing. A confirmation shows what the backup contains before your data is replaced.
- **Automatic local backups:** the latest 3 are saved in this browser before app updates, restores, project imports and project deletions. Each can be restored or downloaded from Settings.
- If storage is full during a restore, changes are rolled back and your data is kept.
- If clipboard or download is blocked, the backup text is shown so you can copy it manually.

## New in v0.2 Stage 1
- **Safe upgrade:** on first load, an automatic copy of your v0.1 data is saved (`se7enverse_v01_backup`). The original key `se7enverse_toolkit_v01` is never removed or rewritten by the upgrade.
- **Project Manager:** create, open, edit, rename and delete (with confirmation) projects; 2D/3D choice, genre, 8 templates, created/modified/opened dates, recent projects on the dashboard.
- **Backup and import/export:** per-project JSON export/import, full backup download, restore from backup (a pre-restore safety copy is kept).
- **Error handling:** storage-full and corrupt-data cases show a message and keep a copy instead of losing data.
- Existing Dashboard, Characters, Quests, World Builder and Assets are unchanged.

## Files
- `index.html` — the whole app (HTML, CSS, JavaScript)
- `README.md`, `LICENSE`

## Storage keys
| Key | Purpose |
|---|---|
| `se7enverse_toolkit_v01` | Characters, quests, locations, assets, activity (unchanged) |
| `se7enverse_projects_v02` | Projects |
| `se7enverse_v01_backup` | One-time automatic copy of v0.1 data |
| `se7enverse_pre_restore` | Safety copy made by Stage 1 restores (no longer written) |
| `se7enverse_autobackups_v02` | Latest 3 automatic backups |
| `se7enverse_app_version`, `se7enverse_meta_v02` | App version and last backup time |

Data lives in this browser on this device only. Use **Download full backup** regularly.

## Deploy (GitHub Pages)
Replace `index.html` in the repository root, commit to `main`, and keep Pages set to *Deploy from a branch → main → / (root)*. The site updates in 1–2 minutes.

## Known limitations (Stage 1)
- Characters, quests, locations and assets are still shared by all projects (per-project data comes in Stage 2).
- Starter scenes are listed but not yet editable; the scene editor, Three.js viewport, sidebar layout and IndexedDB come in later stages.
- Automatic backups live in the same browser storage as your data, so they do not protect against clearing browser data. Only downloaded backups do.
- Tested in desktop Chromium with a Pixel 7 profile; not yet on a physical Android device.
