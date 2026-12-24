# Se7enverse Developer Toolkit — v0.3.0

An open-source game development toolkit for indie developers. Runs entirely in your browser; no server, no cloud sync.

## Version history
- **v0.3.0** Advanced scene editing: multiple selection (Ctrl/Shift-click, Multi button, All), groups with real parent/child transforms, ungroup, duplicate, copy/paste (also across scenes and projects), snapping (position, rotation, scale) with a visible SNAP badge, World/Local space for Move, camera distance/angle/target limits. Existing projects load unchanged (new optional `parent` field; `group` object type).
- v0.2.4 Transform gizmos, touch camera navigation, undo/redo, compact workspace layout.
- v0.2.3 Cone, torus, lights, cameras, material controls, view tools.
- v0.2.2 Project workspace and Three.js scene editor.
- v0.2.1 Data Management: backups, restore, automatic local backups.
- v0.2 Project Manager, templates, safe migration of v0.1 data.
- v0.1 Dashboard, characters, quests, world builder, assets.

## v0.3 editor features
- **Selection:** Ctrl/Shift-click in the viewport or hierarchy toggles objects; on touch screens turn on **Multi** and tap objects (tapping empty space keeps the selection); **All** selects every top-level object; Esc clears. Selected objects are outlined and tinted gold, the hierarchy highlights them, and the Inspector shows a multi-selection panel (bulk visibility, bulk colour, Duplicate / Group / Delete).
- **Multi-object transforms:** the Move / Rotate / Scale gizmo (attached to the most recently selected object) and the ± buttons act on every selected object. Each object transforms independently (no shared pivot); with Snap on, a multi-move snaps the shared offset so the relative layout is kept.
- **Groups:** Group (Ctrl+G) with two or more objects creates a group at their centroid; children keep their world position and become nested. Moving, rotating or scaling the group transforms all children; children can be selected (tap a grouped object once to select its group, again to select the child; or use the hierarchy) and are edited relative to the group. Ungroup (Ctrl+Shift+G) bakes the exact world transform back into each object. Rename groups like any object. One level only: groups cannot be nested. Deleting a group deletes its children.
- **Duplicate / copy / paste:** Ctrl+D, Ctrl+C, Ctrl+V or the buttons. Groups are copied with their children, parent links are remapped, every copy gets a new unique ID, and pasted objects are offset so they do not overlap. The clipboard works across scenes and projects until the page is reloaded.
- **Snapping:** Snap toggle plus selectable steps for position (0.1 to 2), rotation (5 to 90 degrees) and scale (0.05 to 0.5). Settings are remembered in `se7enverse_editor_prefs`. The ± buttons use the snap step.
- **Space:** the World / Local button chooses whether Move handles follow world axes or the object's own axes. Scale handles always follow the object's own axes.
- **Camera limits:** zoom distance 1.5 to 60, the camera cannot flip under the ground or over the pole, and the orbit target is kept within the work area.
- Shortcuts: W/E/R modes, F focus, Delete, Esc, Ctrl+Z / Y / Shift+Z, Ctrl+C / V / D / A / G.

## Gizmos, camera navigation, undo/redo (v0.2.4)
- **Transform gizmos** (Move / Rotate / Scale buttons, or keys W / E / R): red/green/blue X/Y/Z handles drawn on top of the scene at constant screen size. Move drags along an axis; Rotate rings turn the object about the chosen axis (edits the matching rotation value); Scale has axis handles (along the object's local axes) and a gold centre handle for uniform scale. Scale never reaches zero or negative. Handles have large invisible hit areas for fingers. The Inspector updates live while dragging. Mouse and touch both use Pointer Events.
- **Camera:** drag empty space to orbit; wheel or pinch to zoom; right-drag, Shift-drag or two-finger drag to pan. While a gizmo is dragged the camera is disabled; a second finger cancels the gizmo drag and hands control to the camera. The canvas blocks page scrolling (`touch-action:none`). Tapping an object selects it; tap on empty space deselects. Reset view and Focus remain.
- **Undo / Redo** buttons, Ctrl+Z, Ctrl+Y, Ctrl+Shift+Z: object create/delete, gizmo and inspector transforms, rename, colour, material, visibility, scene create/rename/delete. One history per project covering all its scenes, capped at 50 steps / about 3 MB, kept in memory only (cleared on page reload).
- Layout: compact header, full-width toolbar, wider workspace on large screens, single scrollable toolbar row on phones.

## Project Workspace and 3D Scene Editor (v0.2.2)
Tap **Open** on a project to enter its workspace (use **Details** for the old edit form).
- v0.2.3 adds cone and torus primitives, point lights (max 4 per scene, they really light the viewport), camera objects (position, rotation and field of view are saved with the scene; the editor view keeps its own camera), material controls (roughness, metalness, opacity, wireframe, colour), hierarchy visibility toggles, and Reset view / Focus buttons. Mobile uses a low-power renderer (no antialiasing, pixel ratio capped at 1.5).
- Camera controls (OrbitControls): drag to orbit, mouse wheel or pinch to zoom, right-drag or two-finger drag to pan.
- Scenes per project (3D Adventure starts with *Starting Area* and *Ruins*); add, rename, delete (confirmed, backed up) and switch scenes.
- 3D viewport (Three.js r128, orbit camera, grid, ground, ambient + directional light). Add cube, sphere, cylinder, plane. Tap or click to select; drag to orbit.
- Hierarchy (select, rename, delete) and Inspector (name, position, rotation, scale, visibility, colour). Move/Rotate/Scale mode with X/Y/Z and ± buttons. Keys: W/E/R modes, Delete removes selection.
- Scenes autosave after each change, on Save, and when leaving; they are stored inside the project and included in project export and full backups.
- Three.js loads from jsDelivr on first use. For offline use, put `three.min.js` and `OrbitControls.js` (r128) in a `vendor/` folder; the app tries that first.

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

## Known limitations
- Real WebGL rendering, orbit/zoom/pan gestures, lighting appearance, gizmo appearance and real-finger picking were NOT verified in the build environment (no Three.js available offline). Logic, UI and saving were tested with a stand-in; please check the viewport on your devices.
- Rotation gizmo edits one Euler value at a time (X ring = world X, Z ring = the object's own Z, Y in between), not a free-form trackball.
- Groups are one level deep. A non-uniformly scaled, rotated group can shear its children in the viewport; ungroup then bakes an approximation of that shear.
- Multi-object transforms are per-object (no common pivot). The gizmo sits on the most recently selected object.
- The copy clipboard is in memory only.
- The camera has no inertia/damping.
- Undo history is not saved: it is lost when the page reloads.
- Gizmo drag maths, undo/redo, saving and layouts were tested with a stand-in Three.js and synthetic pointer events; real WebGL drawing and real finger gestures still need checking on your phone.
- 2D projects open a workspace with scene management only; the 2D canvas editor is not built yet.
- Scene data is saved in localStorage (IndexedDB not used yet).
- Characters, quests, locations and assets are still shared by all projects (per-project data comes in Stage 2).
- Starter scenes are listed but not yet editable; the scene editor, Three.js viewport, sidebar layout and IndexedDB come in later stages.
- Automatic backups live in the same browser storage as your data, so they do not protect against clearing browser data. Only downloaded backups do.
- Tested in desktop Chromium with a Pixel 7 profile; not yet on a physical Android device.
