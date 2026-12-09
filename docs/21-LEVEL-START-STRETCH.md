# Open issue: the load-in stretch at Ryves Abbey

Status: **open**, split out of the 2026-12-09 overlay-fix work so it does not hold that up. The
overlay fixes themselves are in patches 0026 and 0028 and are unaffected by anything here.

## Symptom

At the start of the Ryves Abbey level, loaded from the owner's save, the 3D world is stretched
horizontally (the character and the item preview most visibly) while the HUD — compass, health bar,
item wheel — keeps its authored shape. After a while, when the camera cuts to the normal follow cam,
the picture becomes normal. Widescreen off renders the same moment correctly at 4:3.

It is specific to this load-in. It does not happen at every level start, and normal gameplay at 16:9
does not show a stretched character.

## What the evidence says

* **The load-in frame ignores the presentation hook.** The owner produced a matched pair: an F11 of
  the level start at 16:9 and one with widescreen off. After aligning the two guest frames, the
  world is identical in *both* axes — the sky band differs by 4.4/255 and the dark tree silhouette
  sits at the same column — while the HUD differs by exactly the overlay pass's compression. So the
  guest never widened this frame; the presenter's horizontal stretch has nothing to undo.
* **Normal gameplay does read the hook, but as a vertical scale.** A deterministic New Game frame at
  guest 9000 dumped at 4:3 and at 16:9 differs in y only (1,086 vertices, max 28,143) and not in x
  (max 0). The presenter's x stretch then produces a uniform zoom, which keeps proportions looking
  normal — which is why the fault is obvious only on the load-in camera.
* **The configured address is a vertical scale.** Patching 0x0C098640 (the TOML's
  `x_scale_address`) from 0.75 to 0.5625 on a New Game frame moves 259 vertices in y and none in x.
* **No `0.75` literal moves x.** A sweep of all 25 `0.75f` occurrences in the boot program, each
  patched to 0.5625 at the same frame, found exactly two that change the frame: 0x0C098640 (y) and
  0x0C16F194 (a single element, about 4 px). The RAM screen-size pairs (640x480, 320x240, 480x360,
  1024x768, …) do not change it either.
* **The HUD is not the problem.** Capture 000's compass measures the compressed 35x39 guest pixels,
  so the overlay pass ran. The uncompressed-HUD hypothesis is dead.

The most likely explanation: the load-in camera builds its projection through a different code path
from the normal camera — possibly from the saved camera state, a staged matrix, or a fixed 4:3
projection — and never reads 0x0C098640. The real horizontal hook is built in code, not stored as
one of the literals we can find by sweeping data.

## Reproducing it

The owner's card lists six saves. The in-game Load screen's layout is **not** the file order:

| on-screen slot | file | level tag | saved |
|---|---|---|---|
| 1 | DRACONUS.001 | treetop | 2026-11-14 |
| 2 | DRACONUS.002 | keep | 2026-11-16 |
| 3 | DRACONUS.003 | firelake | 2026-12-08 |
| 4 | DRACONUS.004 | village | 2026-12-08 |
| **5** | **DRACONUS.006** | **abbey** | **2026-12-09 14:57** |
| 6 | DRACONUS.005 | giant | 2026-12-08 |

The right column is drawn as 006 then 005, so the fifth on-screen entry is 006 (the abbey), which is
what the owner means by "load 5". Menu path used by the probes: Start (title) → Start → Down to
**Load Game** → A → A (choose the VMU) → the save list. The list can be navigated with the d-pad;
the on-screen order is the table above.

At the stretched moment, F11 stores the guest's 4:3 frame (the presenter's stretch is not in it), so a
capture alone cannot show the stretch; pair it with a photo of the window. The 16:9 F11 from
2026-12-09 16:37 was overwritten by the 4:3 one at 18:04 on the Desktop, but the comparison above was
made before that; the 4:3 bundle remains at
`C:\Users\Lawe\Desktop\DraconusRecomp\capture-000.*`. Working copies of both renders and the sweep
are under `work/cap/` and `work/scan075/`.

## Next steps

1. Reproduce the load-in on the dev build from the abbey save (the path above) and capture the display
   list at the first 3D frame and after the camera cut. Confirm the world x is identical with 16:9 and
   4:3 (already true from the owner's pair).
2. Instrument the projection build during the load-in: dump the float pairs/structs the camera writes
   between the loading card and the follow cam, and find the value that changes at the cut. The normal
   camera must read a horizontal scale that the load-in camera does not; the difference between the two
   paths is the hook.
3. Patch that value (or the copied camera matrix) and verify the load-in world x is 0.75 of the 4:3
   frame's, then that the presented picture matches the authored proportions.
4. Until then, widescreen off is the authored 4:3 and looks correct. Do not claim hor+ for this title
   in the README or launcher until the hook is real; the current setting is a uniform zoom in gameplay
   and a pure stretch on this camera.

## Ruled out (do not re-investigate)

* The overlay pass / HUD compression: measured, it runs and is correct.
* A globally broken widescreen: normal gameplay is a uniform zoom, not a stretch.
* 0x0C098640 as a horizontal hook: it moves y only.
* Any `0.75f` literal or screen-size pair in RAM: swept, none moves x.
