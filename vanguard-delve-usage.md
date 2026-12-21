# V - The Vanguard: Storm Delve Outline ESP — Usage and Verification Guide

`vanguard_delve_esp.lua` is a standalone Roblox executor script for **Peroxide**.
While a **Storm Delve** is running, it mark the delve boss, **V - The Vanguard**,
with a coloured **outline** (a Roblox `Highlight` instance) visible through
walls, **plus** an always-on-top `BillboardGui` label above the boss showing its
name and distance in studs. It is a read-only overlay: it does not move your
character, does not fire remotes and does not change your inventory.

This version replaces the earlier per-frame full-Workspace scan and single
Highlight-only overlay. What is new:

- **Event-driven discovery + rare fallback scan.** The script scans Workspace
  once when it starts, then learns about new models from
  `workspace.DescendantAdded` / `workspace.DescendantRemoving` and only re-scans
  Workspace every `CONFIG.RescanInterval` seconds (default 2.5). A frame where
  no rescan is due does **not** call `workspace:GetDescendants()` at all; it
  only update the cached targets and their existing visuals. Highlights and
  billboards are created once per target and reused, never recreated per frame.
- **Three independent renderers + fallback.** Every target gets a `Highlight`
  outline, an always-on-top `BoxHandleAdornment` wireframe box sized to the
  boss's bounding box, **and** an `AlwaysOnTop` `BillboardGui` text label with
  distance. If `Instance.new("Highlight")` is unavailable, a `SelectionBox`
  outline is used instead. If Highlight rendering fails in your executor
  (or the client's 255-Highlight budget is already spent), you should still
  see the box, the billboard label and (when enabled) the SelectionBox.
- **On-screen diagnostics.** A small `ScreenGui` HUD shows loaded status, target
  count, matched model full paths, the chosen render backend, the client's
  current Highlight count against Roblox's 255 cap, and any reconcile error.
  `CONFIG.Debug = true` additionally list candidate models whose name/path
  contain `vanguard`, `sion` or `boss` in the HUD and console.
- **Toggle works even when `gameProcessed` is true.** RightControl (default)
  destroys every visual immediately and recreates them immediately.
- **Narrower Wandenreich rule.** The open-world Wandenreich copy is suppressed
  only when it is clearly open-world (no delve markers present and no
  `delve`-named ancestor), so a delve boss nested under a Wandenreich-named
  container is not silently discarded.
- **The local player character is never targeted.** Only server-owned boss NPC
  Models under Workspace are matched.

Companion files in this project:

| File | Purpose |
|---|---|
| `vanguard_delve_esp.lua` | The script you paste into your executor. |
| `vanguard_probe.lua` | Standalone diagnostic probe to paste when nothing shows: it lists every boss-like Model under Workspace with its full path and runs a Highlight/BillboardGui renderer check on your own character (Section 6, "When nothing shows: run the probe"). |
| `docs/vanguard-delve-reference.md` | Background notes on V - The Vanguard, Storm Delve, the reference APIs, the detection/outline contract and the remaining live-client checks. |
| `tests/fake_roblox.lua`, `tests/vanguard_delve_esp.spec.lua` | Headless test harness (30 checks) used to verify the ESP script outside Roblox. |
| `tests/vanguard_probe.spec.lua` | Headless checks (8) for `vanguard_probe.lua`. |

---

## 1. Install and run

You need a Roblox executor that can run a local script in the Roblox process.
**No Drawing library is required**: the visuals use Roblox's built-in
`Highlight`, `BoxHandleAdornment`, `BillboardGui` and `SelectionBox` classes.

1. Join **Peroxide** and start (or enter) a **Storm Delve**. The boss only
   exists inside an active delve.
2. Open your executor's script editor.
3. Copy the **entire contents** of `vanguard_delve_esp.lua` into the editor.
4. Adjust the `CONFIG` block at the top if you want a different colour, range,
   hotkey, HUD or debug setting (see [Configuration](#2-configuration)).
5. Execute the script while the Roblox window is open. The executor console
   should print a line like:
   `[Vanguard Delve ESP] Loaded - Highlight+BillboardGui+BoxHandleAdornment active for V - The Vanguard. Targets: 1. Highlights in client: 0. Press RightControl to toggle.`
   and no red errors. A small HUD box appears in the top-left corner of the
   screen showing the same status.
6. The visuals are created **immediately** — the script runs its first scan and
   build synchronously while loading, before the next frame, so you do not need
   to wait or move the camera. If the boss has not spawned yet, the script picks
   it up through `workspace.DescendantAdded` on the next frame and the visuals
   appear as soon as the boss model exists in Workspace.
7. Leave the script attached for the whole delve. Pressing the toggle key
   (default **Right Control**) removes every visual; pressing it again recreates
   them immediately. The toggle works even if chat/UI have the key focus
   (`gameProcessed` is ignored on purpose).

> **Re-running / stopping:** Executing the script a second time in the same
> executor session is handled: the new run destroys the previous instance stored
> in `_G.__VANGUARD_DELVE_ESP` (its Highlight, BillboardGui, container folder and
> HUD ScreenGui, and disconnects its listeners) and then starts fresh. This
> depends on your executor sharing `_G` between runs. To stop the script
> yourself, run `_G.__VANGUARD_DELVE_ESP:Destroy()` in the executor console: it
> removes every visual, the `VanguardDelveESP` folder and the HUD, and
> disconnects the frame loop, event listeners and toggle key listener. Use
> `_G.__VANGUARD_DELVE_ESP:GetStatus()` to print the current status/stats table.

> **Embedding / tests:** Setting `_G.VANGUARD_ESP_NO_AUTORUN = true` before
> loading skips the auto-start and the load message; the script then returns
> `M = { Config, Step, Start, Stop, Destroy, GetStatus, Rescan }` for a harness
> to drive. A normal executor run does not need this.

---

## 2. Configuration

All settings live in the `CONFIG` table at the top of `vanguard_delve_esp.lua`.
There is no in-game settings menu, so edit these values in the pasted copy
**before** running the script. The default block in the file is:

```lua
local function makeRGB(r, g, b)
	local ok, value = pcall(function()
		return Color3.fromRGB(r, g, b)
	end)
	if ok and value ~= nil then
		return value
	end
	return { R = r / 255, G = g / 255, B = b / 255 }
end

local CONFIG = {
	Enabled = true, -- start with the ESP switched on
	ToggleKey = "RightControl", -- keyboard key that flips Enabled at runtime
	OutlineColor = makeRGB(255, 60, 60), -- colour of the Highlight outline / SelectionBox / bracket
	FillColor = makeRGB(255, 60, 60), -- Highlight interior colour (invisible while FillTransparency = 1)
	FillTransparency = 1, -- 1 = transparent fill, 0 = solid interior
	OutlineTransparency = 0, -- 0 = fully visible outline, 1 = invisible outline
	MaxDistance = 5000, -- studs; targets farther than this are hidden (when a position is known)
	RescanInterval = 2.5, -- seconds between fallback full-Workspace rescans (events cover the gap)
	ShowHud = true, -- show the diagnostic ScreenGui HUD
	Debug = false, -- true = list candidate models (vanguard/sion/boss) in HUD and console
	SelectionBoxFallback = true, -- use a SelectionBox when Instance.new("Highlight") fails
	AlwaysShowSelectionBox = false, -- true = draw SelectionBox alongside Highlight
	BoxAdornment = true, -- draw an always-on-top BoxHandleAdornment wireframe (through walls) alongside the Highlight
	HighlightLimit = 255, -- Roblox client-wide Highlight cap; the HUD shows the current count and warns near it
	MaxTargets = 8, -- safety cap so we can never approach the 255-Highlight client limit
}
```

| Field | Default | What it controls |
|---|---|---|
| `Enabled` | `true` | Whether the ESP starts switched on when the script runs. `false` starts it hidden; press `ToggleKey` to show it. |
| `ToggleKey` | `"RightControl"` (string) | The keyboard key that turns the ESP on and off while the script keeps running. Any Roblox key name works as a string (`"RightAlt"`, `"F8"`), and an `Enum.KeyCode` item (for example `Enum.KeyCode.RightAlt`) is accepted too; matching is case-insensitive on the key name. |
| `OutlineColor` | `makeRGB(255, 60, 60)` | Colour of the `Highlight.OutlineColor` outline, the `SelectionBox.Color3` fallback line and the billboard text colour accent. `makeRGB` evaluates to `Color3.fromRGB(255, 60, 60)` inside Roblox (a red) and falls back to an `{ R, G, B }` table only when `Color3` is unavailable. |
| `FillColor` | `makeRGB(255, 60, 60)` | Colour of the `Highlight.FillColor` interior. It is invisible with the default `FillTransparency = 1`; it matters only if you lower `FillTransparency`. |
| `FillTransparency` | `1` | `1` = transparent fill (the boss and their effects remain visible through the outline); `0` = solid coloured interior; values in between are semi-transparent. |
| `OutlineTransparency` | `0` | `0` = fully visible outline; `1` = invisible outline. Keep at `0` (or near it) so the outline shows. |
| `MaxDistance` | `5000` | How far from the camera (or your character) the boss may be before the visuals are removed (studs). Targets whose position cannot be read are still shown. |
| `RescanInterval` | `2.5` | Seconds between fallback full-Workspace scans. New boss models are normally picked up immediately by `DescendantAdded`, so raising this lowers background cost further; lowering it makes recovery from missed events faster. Values below `0.25` fall back to `2.5`. |
| `ShowHud` | `true` | Show the diagnostic `ScreenGui` HUD in the top-left corner (`PlayerGui`, falling back to `gethui()` or `CoreGui`). Set `false` to hide it. |
| `Debug` | `false` | When `true`, list every Model whose full path contains `vanguard`, `sion` or `boss` — in the HUD and in the executor console — with its match status (`[TARGET]`, `[not matched]`, `[suppressed: ...]`, `[skipped: ...]`). Use this when nothing is outlined. |
| `SelectionBoxFallback` | `true` | Create a `SelectionBox` outline instead of the `Highlight` whenever `Instance.new("Highlight")` fails. |
| `AlwaysShowSelectionBox` | `false` | Also draw the `SelectionBox` wireframe alongside the Highlight (useful to prove the script is tracking the model even if Highlight rendering is broken in your client). |
| `BoxAdornment` | `true` | Draw an always-on-top `BoxHandleAdornment` wireframe box (`AlwaysOnTop = true`, `ZIndex = 10`, `Shading = Enum.AdornShading.AlwaysOnTop`, `AdornCullingMode = Never`, `Color3 = CONFIG.OutlineColor`) sized to the boss model's bounding box. It does not use a Highlight slot and it draws through walls, so it is the fallback marker when Highlights do not render. Set `false` to turn it off. |
| `HighlightLimit` | `255` | Roblox's client-wide Highlight cap. The HUD shows the counted Highlights already in the client as `Highlights in client: N / 255`; when the count reaches `HighlightLimit - 25` the script also report a warning, because Roblox silently ignores new Highlights over the cap. |
| `MaxTargets` | `8` | Upper bound on targets that receive visuals at once, so the script uses at most 8 Highlight slots of Roblox's 255-Highlight client limit. |

Notes:

- Roblox `Highlight` has **no outline-thickness property**: you can change the
  colour and transparency, but not the outline width. Use the `SelectionBox`
  fallback if you want a thicker line and your client lacks `Highlight` or
  Highlights do not render.
- The toggle key changes `CONFIG.Enabled` at runtime; it does not rewrite the
  file. Re-running the script restores whatever `Enabled` says in the pasted
  copy.

---

## 3. How the boss is identified

The script targets the **server-owned boss NPC Model** under `workspace`
(`workspace.Live` or any other delve container). It never target the local
player's own `Players.LocalPlayer.Character`; the local player is only read for
the camera/distance reference.

- **Discovery.** On Start the script scans `workspace:GetDescendants()` once.
  After that, `workspace.DescendantAdded` catches newly spawned Models on the
  next frame and `workspace.DescendantRemoving` drops removed ones. Workspace
  is only traversed again every `CONFIG.RescanInterval` seconds (or when you
  call `M.Rescan()`), which keeps frame cost near zero.
- **Name matching.** The script normalises a string by lowercasing it and
  stripping every non-alphanumeric character, so `"V - The Vanguard"`,
  `"  V -- THE  VANGUARD! "`, `"V--The--Vanguard"` and `"V_Vanguard"` all
  normalise cleanly. A name is accepted when its normalised form is one of the
  known aliases (`vthevanguard`, `vvanguard`, `vanguard`, `thevanguard`), ends
  in `vanguard`, or contains the standalone word `Sion` (a word test, so
  `Explosion` is not matched). This is checked against, in order:

  1. `model.Name`;
  2. the `DisplayName` of any direct `Humanoid` child;
  3. every segment of the model's full path (`GetFullName()`), so a boss model
     with an unrelated own name still match when it is nested under a
     `Vanguard`/`Sion`-named ancestor.

  Accepted examples: `V - The Vanguard`, `V - Vanguard`, `Vanguard`,
  `Supercharged V - The Vanguard`, `Sion - V the Vanguard`, `Sion`, or a
  `Humanoid.DisplayName` such as `Sion - V the Vanguard`. Rejected:
  `Storm Espada`, `Vanguard of the Storm`, `Explosion`, a model named
  `Boss NPC` with no matching ancestor, and a `Folder` named `Vanguard`.
- **Only Models.** The instance must be a `Model` (`ClassName == "Model"` or
  `:IsA("Model")`); folders, parts and other instances with a matching name
  are ignored.
- **Wandenreich exclusion is narrower.** A model whose own name or an
  ancestor's name contains `wandenreich` is skipped **only when it is clearly
  the open-world copy**:
  - no Storm Delve markers are present in Workspace (`workspace.Live` has no
    `Storm Espada` / `Storm Arrancar` Model, `workspace.Effects` has no
    `RewardBox`, `workspace.Objects` has no `Chest`), **and**
  - the model's own name and ancestor names contain no `delve` string.

  Inside an active delve — or when the path itself contain `Delve` — a boss
  copy nested under a `Wandenreich`-named container is still outlined.
- **Missing or extra Humanoids are tolerated.**
  - A model with **no Humanoid** is still outlined (the boss may use a custom
    health setup or non-standard rig).
  - A model with **multiple Humanoids** is outlined as long as at least one of
    them is alive (`Health > 0`) or its `Health` cannot be read.
  - A model is skipped as dead **only** when it has at least one parented
    Humanoid and every parented Humanoid it has is confirmed to be at
    `Health <= 0`.
  - A missing root part or unreadable position does not block the visuals;
    the position is only used for the billboard distance and the optional
    `MaxDistance` check.
- **One visual set per model.** If a matching model is nested inside another
  matching model, the outermost match wins. When the boss dies (all Humanoids
  confirmed dead) or its model leaves Workspace, its visuals are destroyed.
- **Both sides of the start area are covered.** At the start of a Storm Delve
  the boss picks a random side of the start area. The script finds the boss
  wherever it spawns (initial scan or `DescendantAdded`) and never assumes a
  fixed side or position.

The same rules are written out normatively in `docs/vanguard-delve-reference.md`
(Section 4, Detection, Performance and Visibility Contract).

---

## 4. What you should see on screen

When the ESP is enabled and a matching boss model exists in Workspace:

| Feature | Appearance |
|---|---|
| **Outline** | A coloured silhouette line around the boss's model in `CONFIG.OutlineColor` (default red, `Color3.fromRGB(255, 60, 60)`). It follows the boss's body shape and is rendered **through walls and terrain** (`DepthMode = Enum.HighlightDepthMode.AlwaysOnTop`). |
| **Fill** | None: `FillTransparency = 1` makes the interior transparent so the boss model and their attack effects stay visible. |
| **Always-on-top box** | A red wireframe box drawn with a `BoxHandleAdornment` (`AlwaysOnTop = true`, `ZIndex = 10`, `Shading = Enum.AdornShading.AlwaysOnTop`, `AdornCullingMode = Never`, `Transparency = 0`) fitted to the boss model's bounding box. It does not use a Highlight slot and it draws through walls, so it is the marker that remains when Highlights are ignored (for example when the client is at Roblox's 255-Highlight cap). It needs a `BasePart` on the model (the root part, primary part or first part). |
| **Billboard label** | An `AlwaysOnTop` `BillboardGui` above the boss showing `[ V - THE VANGUARD ] 123m` (name and live distance in studs). This is an independent renderer: it should still show even if Highlight rendering does not work in your executor. |
| **SelectionBox fallback** | If `Instance.new("Highlight")` fails, or `AlwaysShowSelectionBox = true`, a 3D wireframe `SelectionBox` (`SurfaceTransparency = 1`, `Transparency = 0`, `LineThickness = 0.15`, `Color3 = CONFIG.OutlineColor`) is drawn around the model. It is occluded by walls, so it is a secondary fallback. |
| **Diagnostic HUD** | A translucent box in the top-left (`ScreenGui` named `VanguardDelveESP_HUD` in `PlayerGui`, or `CoreGui` when `PlayerGui` is unavailable) showing: `Vanguard Delve ESP [ON]`, `Loaded: running`, `Backend: Highlight+BillboardGui+BoxHandleAdornment`, `Highlights in client: N / 255`, `Targets: N`, each matched model's full path, `Toggle: RightControl`, and `Error: none` (or the reported error). |
| **Workspace folder** | While visuals are active, a Folder named `VanguardDelveESP` exists in `workspace` holding the Highlight / SelectionBox / BoxHandleAdornment instances. When no target remains (or the script is toggled off / stopped), the folder is destroyed. The BillboardGui is parented to the boss's root part (or the container when there is no root part). |

When the ESP is disabled (via `ToggleKey` or `CONFIG.Enabled = false`), or
when no matching model exists in Workspace, or when the boss is farther than
`MaxDistance`, **no Highlight, SelectionBox, BoxHandleAdornment or BillboardGui
remains** — the container folder is removed too. The HUD stays visible showing
`OFF` / `Targets: 0` until `Destroy()`.

Parts added to or removed from the boss model after its outline was attached go
unnoticed by an existing `Highlight` until the script resets `Highlight.Adornee`
once on the model's next `ChildAdded` / `ChildRemoved`; the box follows the
model's bounding box on the next frame. Neither happens every frame.

If you ever find more than one matching model at once, each one gets its own
outline and billboard (up to `MaxTargets`); normally there is only the delve
boss.

---

## 5. In-game verification checklist (Storm Delve run)

Run through these checks in one real Storm Delve to confirm the script works in
your session. Tick each line as you go.

1. **Load check + HUD.** Join Peroxide, enter the Storm Delve, paste
   `vanguard_delve_esp.lua` into your executor with `Enabled = true` and execute
   it. The console should print the `[Vanguard Delve ESP] Loaded - ...` line and
   no red errors. Confirm the HUD box appears in the top-left corner showing
   `Loaded: running`, `Backend: Highlight+BillboardGui`, `Targets: ...` and
   `Error: none`.
2. **Spawn check — both sides.** At the start area, look around the full 360°
   and check both sides of the start area, because V - The Vanguard picks a
   random side (a dark music cue marks his spawn). If the boss is not in
   Workspace yet, wait a few seconds: the script picks it up through
   `DescendantAdded` and the HUD `Targets:` count and the model path line should
   update within a frame.
3. **Outline check.** Look at the boss with a wall, terrain or another mob
   between you and the boss: the coloured Highlight outline must still be
   visible through the obstacle. Confirm there is no coloured fill over the boss.
4. **Billboard check.** Above the boss you should see the `[ V - ... ] NNm`
   label regardless of walls (`BillboardGui.AlwaysOnTop = true`). Walk closer
   and further away: the distance in metres/studs must update live.
5. **Fallback check (only if the outline is missing).** If you see the box or
   the billboard label but **no** Highlight outline, check the HUD
   `Highlights in client: N / 255` line first: at or near 255 another script in
   your executor has used up Roblox's Highlight budget and the Highlight is
   silently ignored, while the box and billboard remain. To test the
   `SelectionBox` too, set `AlwaysShowSelectionBox = true` and re-run. Record in
   your report which renderers were visible (Highlight / BoxHandleAdornment /
   BillboardGui / SelectionBox) so the default can be adjusted.
6. **Probe (only if nothing shows at all).** Paste `vanguard_probe.lua` into
   your executor inside the delve. The always-on-top probe panel lists every
   boss-like Model under Workspace with its full path, Humanoid health and
   ancestor names, and it briefly put a bright green Highlight plus a label on
   your own character to prove whether Highlight and BillboardGui render in your
   client at all. Press `H` to put temporary cyan Highlights on the listed
   candidates, `RightControl` to rescan, and run
   `_G.__VANGUARD_PROBE:Destroy()` when you are done. Copy the console output
   into your report.
7. **Debug check (only if nothing matches).** Set `Debug = true` in the pasted
   copy and re-run inside the delve. The HUD and executor console will list
   every model whose name/path contains `vanguard`, `sion` or `boss` with a
   status (`[TARGET]`, `[not matched]`, `[suppressed: ...]`, `[skipped: ...]`).
   Record the boss's real full path and name.
8. **Wandenreich exclusion check.** After leaving the delve (or whenever you can
   reach the open-world Wandenreich area), stand near the Wandenreich NPC copy
   (the one that shares V - the Vanguard's name / `Sion` name). It must **not**
   get an outline or billboard outside a delve. If it does, run the Debug check
   and note whether the open-world copy has a `Wandenreich`-named ancestor and
   whether `workspace.Live`/`Effects`/`Objects` markers were present.
9. **Toggle check.** Press **Right Control** (or your custom `ToggleKey`) even
   while chat is open or a UI element has focus: the outline, billboard and
   `VanguardDelveESP` folder must vanish immediately and the HUD must show
   `[OFF]` / `Targets: 0`. Press it again: the visuals must come back
   immediately.
10. **Range check (optional).** Set `MaxDistance` to a small value such as `100`,
   re-run the script, and walk away from the boss. The visuals must disappear
   past 100 studs and return when you come back. Restore `MaxDistance = 5000`
   afterwards.
11. **Exit and cleanup check.** Kill the boss, finish the delve, or leave the
    delve so the boss despawns. As soon as the boss's Humanoids are all dead or
    the model is removed, the visuals must disappear — no leftover Highlight,
    BillboardGui or `VanguardDelveESP` folder anywhere, and the HUD `Targets:`
    count must return to 0. Run `_G.__VANGUARD_DELVE_ESP:Destroy()` in the
    executor console (or press Stop in the executor) and confirm the HUD and
    visuals stay gone.
12. **Re-entry check (optional).** Start a second delve and confirm the script
    finds the boss again on its newly chosen random side without needing a
    rejoin. If it does not, stop and re-run the script at the start of the
    delve.
13. **Performance check.** Watch your FPS during the delve: with discovery
    event-driven and rescans limited to once every 2.5 seconds, frame cost should
    be negligible even with many mobs in `workspace.Live`.

---

## 6. Troubleshooting

### Nothing appears — read the HUD first

The HUD in the top-left corner answers most questions without the console:

- **`Loaded: running` and `Targets: 0`.** The script runs but no model match.
  Set `Debug = true`, re-run and read the `Candidates (debug)` section and the
  console `[debug]` lines. Compare the real boss model's name and full path
  against Section 3.
- **`Targets: 1` but nothing visible.** The model was matched but the renderers
  failed to create or render. Read the HUD `Highlights in client: N / 255`
  line first: at or near 255 another script in your executor has used up
  Roblox's Highlight budget, so Highlights are silently ignored while the
  `BoxHandleAdornment` box and the BillboardGui label remain visible. Check
  the HUD `Error:` line and the console warnings. If Highlight, box and
  billboard are all missing, paste `vanguard_probe.lua` (below).
- **`Error:` line is not `none`.** The message names what failed (for example
  `Instance.new('Highlight') failed: ...`, a styling/parenting error, or
  `Client already has 244 Highlight instances (limit 255); ...`). Copy it into
  your report.
- **The `Loaded` line never printed.** The script did not run: check that the
  executor is attached to the Roblox process, that you clicked **Execute** (not
  merely saved the script in the editor), and that the Roblox window is focused.

### When nothing shows: run the probe

Paste the whole of `vanguard_probe.lua` into your executor while you are in the
Storm Delve. It does not change anything in the game and it never touch another
script's instances. Within a second it shows an always-on-top panel in the
top-left corner and writes the same list to the executor console:

- Every `Model` under `Workspace` whose Name, full path or direct
  `Humanoid.DisplayName` contains `vanguard`, `sion`, `boss`, `espada` or
  `arrancar` (player characters are excluded), with `FullName`, `ClassName`,
  the parent chain, Humanoid health, direct `BasePart` count, whether an
  ancestor name contains `wandenreich`, the distance, and whether
  `vanguard_delve_esp.lua` would accept the model.
- A **renderer check** on your own character for 10 seconds: a bright green
  `Highlight` around you plus a `BillboardGui` label above your head. If you
  can see those, Highlight and BillboardGui rendering work in this client, and
  any remaining problem is down to detection or where the boss model sits. If
  you cannot see the green outline, the client is not rendering executor-created
  Highlights at all; the ESP's `BoxHandleAdornment` box and BillboardGui label
  remain as the independent markers.
- Press `H` to put temporary cyan Highlights on every listed NPC candidate for
  10 seconds (press `H` again to remove them early), `RightControl` to clean up,
  rescan and restart the renderer check, and run
  `_G.__VANGUARD_PROBE:Destroy()` to remove the panel and every temporary
  instance.

The probe has its own `CONFIG` block at the top (`SelfTestSeconds`,
`CandidateHighlightSeconds`, `MatchKeywords`, `MaxResults`, `ShowPanel`,
`PanelMaxLines`, and the key names) if you want to change any of it.

### Highlight support

In the executor console run
`print(pcall(function() local h = Instance.new("Highlight") return h.ClassName end))`.
A working client prints `true Highlight`. If `Highlight` is unavailable, the
script should create a `SelectionBox` fallback instead — check Workspace for a
`SelectionBox` inside the `VanguardDelveESP` folder and the HUD `Backend:` line.

### No match — the boss is alive but nothing is outlined

Run this read-only diagnostic in your executor console inside the delve:

```lua
for _, item in ipairs(workspace:GetDescendants()) do
	if item:IsA("Model") then
		local humanoids = {}
		for _, child in ipairs(item:GetChildren()) do
			if child:IsA("Humanoid") then
				table.insert(humanoids, tostring(child.Health))
			end
		end
		local full = item:GetFullName()
		local lower = string.lower(full)
		if string.find(lower, "vanguard", 1, true) ~= nil
			or string.find(lower, "sion", 1, true) ~= nil
			or string.find(lower, "boss", 1, true) ~= nil then
			print(full, "humanoids=" .. #humanoids .. "[" .. table.concat(humanoids, ",") .. "]")
		end
	end
end

for _, item in ipairs(workspace:GetDescendants()) do
	if item:IsA("Highlight") then
		print("Highlight:", item:GetFullName(), "adornee=", tostring(item.Adornee), "depth=", tostring(item.DepthMode),
			"fill=", tostring(item.FillTransparency), "outline=", tostring(item.OutlineTransparency))
	elseif item:IsA("BoxHandleAdornment") and item.Name == "VanguardDelveESP_Box" then
		print("Box:", item:GetFullName(), "adornee=", tostring(item.Adornee), "alwaysOnTop=", tostring(item.AlwaysOnTop),
			"zIndex=", tostring(item.ZIndex), "size=", tostring(item.Size))
	elseif item:IsA("BillboardGui") and item.Name == "VanguardDelveESP_Tag" then
		print("Billboard:", item:GetFullName(), "adornee=", tostring(item.Adornee), "alwaysOnTop=", tostring(item.AlwaysOnTop))
	end
end
```

Or simply paste `vanguard_probe.lua`; it runs the same kind of scan and a
Highlight/BillboardGui renderer check for you.

- **Check the model name and path.** The script accepts models whose Name,
  direct Humanoid DisplayName or full-path segment normalise to an accepted
  alias, end in `vanguard`, or contain the standalone word `Sion`. If the boss
  model appears with an unexpected name, record it and add the observed
  normalised name as a new `true` entry in the `MATCH_NAMES` table near the top
  of `vanguard_delve_esp.lua`, or extend `isAcceptedName`, then re-run.
- **Check the path rule.** A boss model whose own name is unrelated is still
  matched when any segment of its full path matches (for example it is nested
  under a folder/model named `V - The Vanguard`). A model whose own path contains
  no such segment and whose own name does not match is intentionally ignored.
- **Check liveness.** If the boss model exists but every one of its Humanoids
  have `Health <= 0`, it is treated as dead and skipped by design.
- **Check the Wandenreich exclusion.** If the model is skipped with
  `[suppressed: open-world Wandenreich copy]`, it has a `wandenreich`-named
  ancestor/own name and no delve markers/path were detected. Inside an active
  delve (`Storm Espada`/`Storm Arrancar` in `Live`, `RewardBox` in `Effects`,
  `Chest` in `Objects`) or under a `delve`-named path it is kept.
- **Check the range.** Move closer than `MaxDistance` (or raise `MaxDistance`).
- **Check you are in a delve.** The boss does not exist outside an active Storm
  Delve.

### Visuals appear on the wrong model or on the Wandenreich copy

- The Wandenreich copy is excluded only outside a delve or delve-named path
  (see Section 3). If the open-world NPC does not sit under an object whose
  name contains `Wandenreich`, run the Debug check and record its
  `GetFullName()`.
- The standalone word `Sion` is accepted because Peroxide's Trello card for
  this boss is titled "Sion - V the Vanguard" and a public Storm Delve ESP
  script match the live model on `"Sion"`. If another unrelated model named
  `Sion` exists in Workspace, record its full path so the rule can be narrowed.
- The local player character is never targeted, even if its name or path would
  match.

### Toggle key does not respond

- The script ignores `gameProcessed`, so the key works even with chat or a game
  UI focused. If the key still does nothing, your executor or another script
  may be using **Right Control** as its own hotkey. Change `ToggleKey` to
  another key (for example `"RightAlt"` or `Enum.KeyCode.F8`) and re-run.
- On mobile executors there is no keyboard; edit `Enabled = true` and re-run the
  script when you want the ESP on.

### Executor permissions and environment

- Execute the script into the Roblox process while you are in the game with
  "execute/attach" permission enabled in the executor; a script left in the
  editor without attaching does nothing.
- The script needs read access to `workspace`, `RunService`,
  `UserInputService`, `Players`, plus `Instance.new` for `Highlight`,
  `BoxHandleAdornment`, `SelectionBox`, `BillboardGui`, `TextLabel`,
  `ScreenGui` and `Folder`. It
  makes no HTTP requests, reads no external files and uses no executor-specific
  functions — in particular it does **not** need `Drawing` or
  `DrawingImmediate`.
- Failures are reported through `warn("[Vanguard Delve ESP] ...")` and stored
  in the HUD/status rather than swallowed. Frame updates are wrapped so a
  transient error is stored on the module (`M.Step()` returns `false, message`
  and the HUD `Error:` line shows it) rather than killing the loop.

---

## 7. Limitations and what still needs live confirmation

This guide and the script were written from research notes and headless tests;
they have **not** been run against live Roblox/Peroxide with a real executor.
The following points still need confirmation in a real game session:

- **Highlight rendering in your executor/client.** Whether
  `Instance.new("Highlight")` exists, and whether a Highlight parented to a
  `VanguardDelveESP` Folder in `workspace` renders around the boss with
  `DepthMode = AlwaysOnTop`, `FillTransparency = 1`, `OutlineTransparency = 0`.
  If the Highlight does not render but the box or the BillboardGui does, the
  box, billboard and `SelectionBox` fallback are the working markers.
- **BoxHandleAdornment rendering.** Whether `Instance.new("BoxHandleAdornment")`
  exists in your client and renders through walls when parented to the
  `VanguardDelveESP` Folder with `Adornee` set to the boss's root part,
  `AlwaysOnTop = true`, `ZIndex = 10` and `Shading = Enum.AdornShading.AlwaysOnTop`.
  The script also need the boss model to contain at least one `BasePart` for
  the box to attach.
- **BillboardGui rendering.** Whether a `BillboardGui` parented to the boss's
  root part (with `Adornee` set to that part) with `AlwaysOnTop = true` renders
  above the boss in your executor; if not, the script can be adjusted to parent
  it to `PlayerGui` with `Adornee` set instead.
- **HUD parent.** Whether `PlayerGui` is reachable from the executor (the script
  fall back to `gethui()` or `CoreGui`); some executors hide `PlayerGui` or
  require `CoreGui`.
- **Boss model name and path.** The live delve boss model's `Name`, its
  `Humanoid.DisplayName` and its full ancestry. Peroxide's Trello card for this
  boss is titled "Sion - V the Vanguard" and a public Storm Delve ESP script
  match the live model on the word `"Sion"`; the current matcher accepts
  Vanguard names, path segments and the standalone word `Sion`, but the exact
  in-game model name still needs confirmation.
- **Wandenreich copy path.** Whether the open-world copy sits under an ancestor
  whose name contains `Wandenreich`, and whether delve markers
  (`Storm Espada`, `RewardBox`, `Chest`) are absent in the open world and
  present only inside a delve. If markers persist in the open world, the rule
  may need tightening.
- **Humanoid setup and death behaviour.** How many Humanoids the live boss has,
  whether `Health` is readable, and whether the model disappears or its
  Humanoids reach 0 HP on death/despawn (this determines when the visuals
  disappear on their own).
- **StreamingEnabled.** Whether the boss model exists in the client's Workspace
  tree while the boss is far away, or only after it streams in.
- **The 255 Highlight limit.** Whether other scripts in the executor already
  use Highlight slots. This script uses exactly one Highlight per target and
  caps targets at `MaxTargets = 8`, and the HUD `Highlights in client:` line
  (counted once per fallback rescan, every 2.5 s) show how many are already in
  the client. The count use `game:QueryDescendants` where the client has that
  method and fall back to a scan otherwise.
- **Spawn timing and side selection.** How long after entering the delve the
  boss spawns, and whether "random side of the start area" can put it beyond
  `MaxDistance` at the start.
- **Mobile controls.** The default `ToggleKey` (`RightControl`) requires a
  keyboard.
- **Re-execution and Stop behaviour.** Whether your executor shares `_G`
  between runs (so the previous instance is destroyed when you run the script
  again) and whether its Stop button runs `Destroy()` or merely kills the
  script.

Report any mismatch with the live game (model name, boss path, Wandenreich
path, Highlight/Billboard rendering, HUD visibility, Humanoid health properties,
console errors) so the script and this guide can be corrected.
