# 20 — RecompLauncher feedback: what each recommendation means

**Status:** analysis, 2026-11-26. Applies to the 1.2.5 release.
**Scope:** the nine items RecompLauncher returned after reviewing the 1.2.5
`recomplauncher.json` and release. This note says what each one means for this
project, whether it is feasible here, and what it would cost. It is not a
commitment to implement any of them.

**Our size scale** (from [07-ROADMAP.md](07-ROADMAP.md#L149-L153)): S ≈ days,
M ≈ 2–6 weeks, L ≈ 1–3 months, XL ≈ multi-month. The figure in brackets is the
engineering estimate, not calendar time.

## The short version

| # | Their item (their size) | What it means here | Feasibility | Our estimate |
|---|---|---|---|---|
| 1 | **One data folder** (medium) | Everything is in `%APPDATA%\dream-recomp`; `{data}` / `RECOMPLAUNCHER_DATA` is ignored, so settings, bindings, card and logs do not travel with the game. Only the card is in `saves`. | High; no upstream dependency | **M-low** (≈1–2 weeks) |
| 2 | **Recomp Achievements** (large) | No achievements, Beaten/Mastered or leaderboards. The SDK is not integrated and no achievement list exists; the list needs game-state addresses and a full play-through. | High technically; gated by M7 | **L** (≈1–3 months) |
| 3 | **Linux / Steam Deck** (large) | Windows x64 only. The engine is already cross-platform; the frozen launcher, updater and release script are the blockers. | High for a Proton test; medium-high for a native build | **S–M** to test Proton; **L** native (≈4–8 weeks) |
| 4 | **Launcher-side disc check** (medium) | RecompLauncher cannot read a Dreamcast ID, so it cannot auto-find the player's disc; `check` is empty, so no verified copy. `prepare` catches a wrong disc one step later. | Low on our side; the real fix is upstream | **S** (≈1 day) + upstream M |
| 5 | **Controller quit** (small) | Escape is the only quit. A pad can open the binding screen, but not leave the game. | High | **S** (≈1–2 days) |
| 6 | **Big Picture** (small) | `RECOMPLAUNCHER_MODE` / `RECOMPLAUNCHER_PAD` are not read; Big Picture starts windowed and keyboard-first. | High | **S** (≈1–2 days) |
| 7 | **portable.txt** (small–medium) | No portable data root; a copy on a USB stick still writes to `%APPDATA%`. | High once #1 exists | **S** on top of #1 (≈1 day); **M** alone |
| 8 | **Distinct exit code** (small) | Every startup failure returns 2; `exit_codes` can only give one general sentence. | High | **XS–S** (≈0.5–1 day) |
| 9 | **Release naming** (small) | `-win64.zip` is accepted, but `-Windows-x64.zip` is the recommended spelling. | Trivial | **XS** (<1 hour + re-upload) |

**Verdict.** Four are cheap enough to do in the next release without touching the
core: #5 controller quit, #6 Big Picture, #8 exit codes, #9 release naming. Two
form a natural pair and are the best value: #1 data root and #7 portable.txt.
#4 is mostly an upstream request, and the project already has the exact data to
make it easy for RecompLauncher. #2 and #3 are real projects and should not
displace M7 ([12-HANDOVER.md](12-HANDOVER.md#L574-L585)); #3 also has a cheap
Proton test that should be run before anyone commits to the L.

## Where we are today

- 1.2.1 added RecompLauncher support: `--prepare` / `--play`, the manifest, and
  the settings on the game's page ([RELEASE-NOTES.md](../RELEASE-NOTES.md#L23-L38)).
  1.2.5 is current ([README.md](../README.md#L7)).
- The manifest already declares the exact card path and the three folders
  ([recomplauncher.json](../recomplauncher.json#L220-L225)). That is the workaround
  the reviewer describes: saves are backed up, but the rest of the data is not
  moved or carried.
- All per-user data was consolidated under `%APPDATA%\dream-recomp` by patch 042
  ([ENGINE-CHANGES.md](ENGINE-CHANGES.md#L2939-L2961)): `launcher.json`,
  `bindings.txt`, `saves/draconus/vmu_a1.bin`, `logs`, and the updater's state.
  That consolidation is exactly what makes a single relocatable root cheap now.
- The manifest has no `check`; `exit_codes` has only `"2"`; `targets` is
  `["Windows"]`; there is no achievement code and no Linux asset.

## 1. One data folder (medium)

**What they said.** Settings, bindings, the VMU card and logs stay in
`%APPDATA%\dream-recomp`; there is no single `--data` / `RECOMPLAUNCHER_DATA`
option to move them with the game. They declared the exact saves path instead.

**What it means.** RecompLauncher gives a manifest-bearing game `{data}` (which
is `<install>\recompdata`) as `RECOMPLAUNCHER_DATA`, and expects the game to write
everything there. This game ignores it. Consequences:

- On uninstall or a move, the game folder goes but the data stays behind. The
  launcher's backup only covers the paths in `saves`, and today that is only the
  card. A player who loses their bindings and display settings gets no warning.
- A portable copy on a USB stick is not portable: it still writes into the
  user's profile, which may not even exist on the target machine.
- The launcher's own `Open settings folder` button and the game's files agree,
  but only because both point at `%APPDATA%`.

**Feasibility.** High, and the groundwork is already there:

- The engine has one place for the card and crash logs (`host_data_dir()`,
  [boot_main.cpp](../engine/runtime/boot/boot_main.cpp#L2371-L2410)) and an
  explicit `--bindings` override ([boot_main.cpp](../engine/runtime/boot/boot_main.cpp#L2912-L2915));
  the boot can derive the bindings path from the data root instead of calling
  `default_bindings_path()`.
- The launcher already derives `USER_DIR`, `SETTINGS`, `LOGS_DIR` and
  `SAVES_DIR` from one expression ([launcher.py](../tools/launcher.py#L107-L129)).
- The launcher's `--prepare` and `--play` are the only entry points
  RecompLauncher uses ([launcher.py](../tools/launcher.py#L1064-L1151)), so a
  `--data` option can be threaded through both without touching the UI logic.

The one real risk is migration: a player who already has saves must keep them
when the root moves.

**What we would do.**

1. Define one resolution order, used by both programs:
   `--data DIR` → `RECOMPLAUNCHER_DATA` → `portable.txt` (see #7) → the
   platform's per-user directory.
2. Engine: parse `--data`; use it for the default VMU, the default
   `bindings.txt` and the crash-log root. Keep `--vmu` and `--bindings` as
   explicit overrides. No change to `window.cpp` is needed if the boot passes
   the bindings path.
3. Launcher: compute the root before `USER_DIR`; pass `--data` to the engine;
   make the folder buttons open the new root.
4. Migrate once, idempotently, before the first read: if the new root has no
   `launcher.json`, `bindings.txt` or `saves/draconus`, copy them from the old
   per-user root. Run it in `--prepare`, `--play` and the windowed startup (all
   are idempotent). Copy, never move; leave the old tree as a fallback for one
   release. Do not copy `updates.json` / `update.log` (machine-specific).
5. Manifest: `saves` becomes `{data}/saves/draconus`; `folders.settings` becomes
   `{data}`; `folders.logs` becomes `{data}/logs`. For `config.file`, use the
   two-entry form so the transition is safe:
   `{data}/launcher.json` **if it exists**, else the per-user file. RecompLauncher
   then edits whichever file the game will actually read.
6. Keep the old per-user path as the fallback for a manual run without
   `RECOMPLAUNCHER_DATA` and without `portable.txt`.

**Estimate.** M-low, ≈1–2 weeks: 2–3 days engine, 2–3 days launcher and
migration, 1 day manifest/docs, 1–2 days testing both front ends and the old/new
layouts. The migration test is the part not to skimp on: an upgrade that loses a
VMU is worse than data living in the wrong folder.

**Verdict.** Do it. It is the highest-value item after the couch fixes, and it
is a prerequisite for #7.

## 2. Recomp Achievements (large)

**What they said.** No achievements, Beaten/Mastered or leaderboards yet;
[RecompAchievements](https://github.com/elripalda/RecompAchievements) is the
system.

**What it means.** RecompLauncher's achievement system is a small C library that
reports unlocks to the launcher over a local pipe. A recomp uses one of three
modes: native (Xbox 360), memory rules on the console's RAM, or events fired
from its own code. Draconus has no native achievements, so it would use memory
rules and, where memory is awkward, events. The list itself (ids, names,
triggers, points, leaderboards) is hosted by RecompLauncher and can be changed
without a game update. "Beaten" is the story completion, "Mastered" is every
achievement, and both are calculated by the launcher.

**Feasibility.** High technically, low in content readiness:

- The engine owns the full 16 MB guest RAM ([dc_memory.h](../engine/runtime/include/dream/runtime/mem/dc_memory.h#L112-L123)),
  so a `read_ram` callback is a direct `0x8C000000`-relative copy. There is a
  natural once-per-frame hook at `sys.spg.on_vblank_out`
  ([boot_main.cpp](../engine/runtime/boot/boot_main.cpp#L3572-L3597)).
- The library's `rl_ach_init("dc", read_ram, ...)` is console-agnostic; the
  console string is passed to the launcher, and the list's rules are what name
  addresses. `rl_ach_frame()`, `rl_ach_save_loaded()` and `rl_ach_casual()` are
  the other hooks. Integration is C99, no external services. The SDK is in
  alpha, so pin a version.
- The hard part is the list. Nothing in this tree maps the game's level,
  boss, item or completion state to addresses. The project has not decoded the
  `.IMG` scripts ([02-DRACONUS-TECHNICAL.md](02-DRACONUS-TECHNICAL.md#L59-L75)).
  Finding stable rules needs a memory viewer (RecompLauncher's dev tools have
  one) and time in the game. "Beaten" needs the final boss and credits, which
  are exactly the part M7 has not verified ([README.md](../README.md#L11)).
- "Mastered" requires every achievement to be reachable offline, so the list
  cannot include anything that depends on a level or mode we cannot test.

**Estimate.** Two separable pieces:

- SDK integration and a memory-read proof (one debug achievement): **S–M**,
  ≈1–2 weeks including the engine patch, build integration and fake-launcher
  testing.
- Achievement list and verification: **L**, ≈3–6 weeks of reverse engineering
  and play-testing for a 20–30 achievement set, plus the M7 dependency for the
  story completion. Leaderboards add another M if wanted.

The overall "large" is honest, but the code is the small half.

**Verdict.** Not now. Do it after M7, or run a small pilot (8–10 achievements
for the first three levels) to validate the pipeline with RecompLauncher. A
partial list can ship, but Beaten/Mastered cannot be claimed until the story is
verified. Confirm with RecompLauncher that their list tooling accepts Dreamcast
addresses before committing.

## 3. Linux / Steam Deck build (large)

**What they said.** Windows x64 only.

**What it means.** Linux and Steam Deck players get the Windows build, or
nothing. RecompLauncher can run a Windows program through Proton for setup and
play (its developer guide says a Windows `.exe`/`.bat` step runs through the same
Proton the game plays with), so the Windows build may already be usable on a
Deck. But it is not a supported native release: the launcher is a frozen Windows
`.exe`, the updater is PowerShell, and the release script assembles a Windows
folder with the VC++ runtime.

**Feasibility.** Better than "Windows x64 only" suggests:

- The upstream engine is explicitly cross-platform: "produces a native
  executable for macOS, Windows or Linux" ([engine/README.md](../engine/README.md#L3-L4)),
  and `host_data_dir()` already has macOS and XDG branches
  ([boot_main.cpp](../engine/runtime/boot/boot_main.cpp#L2379-L2390)).
- The renderer is Vulkan + SDL3, and libchdr is vendored
  ([CMakeLists.txt](../engine/CMakeLists.txt#L21-L51)); both are portable.
- The Tk launcher is mostly portable already: the Windows display enumeration
  is guarded by `sys.platform`
  ([launcher.py](../tools/launcher.py#L807-L808)), the work-area query likewise
  ([launcher.py](../tools/launcher.py#L942-L953)), and folder opening has
  `xdg-open` ([launcher.py](../tools/launcher.py#L2179-L2186)).
- The blockers are concentrated: the frozen build is Windows-only
  ([build-launcher.ps1](../tools/build-launcher.ps1)), the frozen launcher hardcodes
  `DraconusRecomp.exe` ([launcher.py](../tools/launcher.py#L86-L90)), the updater
  writes and runs a PowerShell script ([launcher.py](../tools/launcher.py#L2136-L2159)),
  and `build-release.ps1` copies the VC++ runtime. The Windows-only engine
  patches are the UTF-16 path helper, the SEH crash handler, the XInput fallback
  and RenHDrum; RenHDrum can simply be absent on Linux (plain SDL rumble remains).

**Two tracks, do them in this order.**

1. **Proton validation (cheap).** Install the existing Windows zip through
   RecompLauncher on a Deck, run `--prepare` and `--play`, and test: CHD and GDI,
   Vulkan, SDL3 pads, audio, VMU save/load, borderless, suspend/resume, and
   performance at 1x/2x. This is **S–M** (≈2–5 days) and answers whether a native
   build is needed at all. It also exercises the Windows-only paths under Wine
   before we port them.
2. **Native build (only if the test says so).** Build the engine with GCC/Clang
   in an Ubuntu 22.04 container (glibc 2.35), guard the Windows-only patches,
   build the launcher with PyInstaller for Linux (or disable self-update there),
   produce the tarball **and** AppImage RecompLauncher asks for, and test on the
   Deck. **L**, ≈4–8 weeks: 1–2 weeks engine, 1–2 weeks launcher, 1 week
   packaging/CI, 1–2 weeks Deck validation. The 800p/60 Hz target and the
   640×480 source are comfortable for the Deck; the risk is the launcher and the
   release plumbing, not the game.

**Verdict.** Don't commit to a native port yet. Run the Proton test now; if it
passes, document it and treat native Linux as a post-M7 project. If it fails,
the failure list is the native port's work breakdown.

## 4. Launcher-side disc check (medium)

**What they said.** The launcher cannot read a Dreamcast CHD for `iso9660`/ids,
so `check` is empty; `prepare` verifies the copy one step later, and the launcher
cannot auto-find the player's disc in their folders.

**What it means.** Easy Setup has no way to recognise the player's copy: the
launcher cannot read a Dreamcast ID from a CHD and has no IP.BIN branch, so the
copy cannot be auto-found in a ROM folder. With no `check`, the game page also
cannot show a verified copy. The player browses to the file; `prepare` then
verifies it and shows a clear message. The cost is one extra step and the loss
of auto-find, not a broken setup.

**Feasibility on our side: low, and deliberately so.** The current manifest has
no `check` at all ([recomplauncher.json](../recomplauncher.json#L6-L12)). The
tempting additions do not work:

- `check.iso9660` is read from the disc's data tracks. Draconus's ISO spans two
  data tracks (03 and 05) — the project's own reader exists because of that
  ([draconus-disc/README.md](../tools/draconus-disc/README.md#L10-L15)). A
  single-track reader may not see the whole tree, and a CHD cannot be read at
  all, so the check is either ineffective or a source of false rejections.
- `check.ids` relies on the launcher's `copy_id`. That function explicitly
  returns `None` for a CHD ("a CHD, another console") and has no Dreamcast
  branch; it reads N64, GameCube/Wii, PlayStation, Switch, Xbox and PS3/PS4/PS5,
  not IP.BIN. A Dreamcast id in the manifest would therefore never match.
- `check.file` applies to a folder input; this input is a file.
- `dumps` is a CRC32 of a known whole dump. A Redump Dreamcast set is a sheet
  plus tracks, not one file, and a CHD's CRC32 depends on the container. It is
  not a reliable identity for this game.

**The real fix is upstream, and it is small.** This project already has the
exact data RecompLauncher needs:

- A CHD v5 header carries the SHA-1 of the raw disc data, and
  `dracdisc/chd.py` verifies a CHD by reading that header only — no
  decompression ([chd.py](../tools/draconus-disc/dracdisc/chd.py#L1-L7)). The value
  for the supported USA dump is `fd66b0a377fa44672224b37d61c98b969e851578`
  ([known.py](../tools/draconus-disc/dracdisc/known.py#L25-L28)).
- The GDI's IP.BIN carries the product (`F888` at `0x20`) and licence
  (`T-40203N` at `0x70`); `dracdisc/cli.py` already parses both
  ([cli.py](../tools/draconus-disc/dracdisc/cli.py#L29-L44)). Reading the first
  high-density sector is enough; no ISO walk, no multi-track problem.
- The boot file and its SHA-256 are known
  ([known.py](../tools/draconus-disc/dracdisc/known.py#L17-L23)).

A `check.chd_sha1` field (or an extension to `dumps`) plus a Dreamcast branch in
`copy_id` reading IP.BIN would give a verified CHD check, a GDI check, and
auto-find, with no decompression. That is a **M** change on RecompLauncher's
side, not ours.

**Estimate.** **S** on our side (≈1 day): test whether `check.iso9660` is safe
on a real GDI and CHD, and write the upstream request with the values above. Do
not ship a check that can reject a valid CHD. The upstream work is theirs; we
can supply the test dumps and the exact offsets.

**Verdict.** Leave `check` empty until RecompLauncher adds CHD/IP.BIN support.
Keep `prepare` as the verifier; improve its label if we want the player to know
why they are browsing. Do not fake a check.

## 5. Controller quit (small)

**What they said.** Escape is the only quit binding, so a couch player may need
a keyboard. A pad combo in the engine would fix it.

**What it means.** The game is fully playable on a pad, but leaving it is not.
The pad's Back/select button opens the binding screen and East closes it
([window.cpp](../engine/render/src/vk/window.cpp#L27-L39)); the binding screen's
footer is fixed keyboard text, "ARROWS MOVE, RETURN BINDS, ESCAPE CLOSES"
([input_menu.cpp](../engine/render/src/input_menu.cpp#L186-L189)). `Escape` sets
`running_ = false` ([window.cpp](../engine/render/src/vk/window.cpp#L829-L831)),
and there is no pad equivalent. In Big Picture, the player has to reach for a
keyboard to get back to the library.

**Feasibility.** High. The window already tracks both pad navigation controls
as held/pressed, so a combo is a timer, not new input plumbing. Two designs:

- **Hold Select+Start for ~1.2 s.** Select is the pad's Back button that opens
  the binding screen (the engine's `Control::Menu`, SDL's `BACK`); Start is the
  ordinary Start button. Smallest change; works anywhere. Add a
  `quit_requested()` flag and let `boot_main` break when the binding screen is
  closed, so opening the screen with Select and confirming with Start cannot
  accidentally quit. Re-arm only after both buttons are released. Exclude
  capture mode.
- **A QUIT row in the binding screen.** More discoverable and no combo to
  explain, but it adds a menu action and a row. Good follow-up if players ask.

Either way, quitting must be the ordinary clean exit (`running_ = false`), so
the launcher's `--play` returns 0 and RecompLauncher backs up the save straight
away.

**Estimate.** **S**, ≈1–2 days: 0.5 day code, 0.5 day manual pad testing
(Xbox/DualSense/Deck), 0.5 day docs and the keyboard/pad table in the README.

**Verdict.** Do it in the next release. It is the cheapest real couch fix.

## 6. Big Picture (small)

**What they said.** `RECOMPLAUNCHER_MODE` / `RECOMPLAUNCHER_PAD` are not read, so
`bigpicture` does not default to full screen or swap glyphs.

**What it means.** RecompLauncher sets `RECOMPLAUNCHER_MODE=bigpicture` when Play
is pressed in Big Picture, and `RECOMPLAUNCHER_PAD=xbox|playstation` for the
pad that is plugged in. Today `--play` loads the saved settings and builds the
command line ([launcher.py](../tools/launcher.py#L1110-L1151)); the saved
`display_mode` defaults to `windowed`, so a Big Picture launch opens a window.
The in-game binding screen defaults its device row to the keyboard
([input_menu.cpp](../engine/render/src/input_menu.cpp#L165-L167)), which is the
wrong first impression for a couch session.

**Feasibility.** High. The launcher can read the mode in `play_cli` and, when it
is `bigpicture`, pass `--display borderless` if the saved mode is `windowed`
(keep an explicit `borderless`/`exclusive` choice). Do not write the override
back to `launcher.json`: desktop should keep the player's chosen mode. The
engine can read `RECOMPLAUNCHER_PAD` when it opens the binding screen and start
on the pad's device row; the menu already lists every attached device and the
pad buttons already work. The engine has no custom glyph set — the game's
prompts are its own Dreamcast buttons and the binding screen uses text labels —
so "swap glyphs" concretely means "default to the pad's device row and show pad
hints", not a texture swap.

**Estimate.** **S**, ≈1–2 days: 0.5 day launcher, 0.5 day engine menu default,
0.5 day test (Deck/Xbox pad), 0.5 day docs.

**Verdict.** Do it with #5. It makes the first Big Picture session feel native.

## 7. portable.txt (small–medium)

**What they said.** Not supported by the launcher or engine.

**What it means.** A `portable.txt` next to the program should make the game
keep everything in its own folder. Today it does not: the data root is the
per-user directory, so a copy on a USB stick or an external drive writes to the
host profile — and may fail if the profile is read-only or absent. RecompLauncher
also uses `portable.txt` for its own mods/config fallback, so supporting it keeps
the two front ends consistent.

**Feasibility.** High, and it shares the design of #1. Use exactly
`<install>/recompdata` as the portable root, because that is what RecompLauncher
calls `{data}`. Then a portable manual run and a RecompLauncher run use the same
folder, and the manifest does not need a special case.

**What we would do.** Once #1 exists: if `portable.txt` sits next to the
launcher/engine, resolve the data root to `<install>/recompdata`; otherwise use
`--data` / `RECOMPLAUNCHER_DATA` / the per-user fallback. The engine can check
`portable.txt` beside its executable for direct runs. Add the `if` form to
`config.file` only if a manual run and a RecompLauncher run can disagree about
`{data}`; with the shared `recompdata` convention they do not. Do not auto-copy
per-user data into a portable folder: a portable copy should start clean, and
the player can copy their card deliberately.

**Estimate.** **S** on top of #1 (≈1 day); **M** if done alone, because it is
the same data-root work without the rest of #1's value.

**Verdict.** Bundle it with #1. One design, two entry points.

## 8. Distinct exit code for a wrong disc (small)

**What they said.** Every startup failure returns 2, which limits the
`exit_codes` message to a general one.

**What it means.** A wrong disc, a missing disc, a missing engine and a window
or audio failure all look the same to RecompLauncher. The setup screen's
`prepare` progress line already explains a wrong disc, but the play path's
`exit_codes` cannot. If a player swaps the disc after setup, or points the
launcher at the wrong file, they get "the game couldn't start" instead of "that
isn't the USA V1.000 release".

**Feasibility.** High. The codes are positive integers; a crash is an NTSTATUS,
so there is no collision. The changes are localized:

- Engine: the disc open and boot-image failures currently `return 2`
  ([boot_main.cpp](../engine/runtime/boot/boot_main.cpp#L3178-L3188)). Return a
  distinct `3` for "the disc was refused" (unreadable, wrong release, boot hash
  mismatch).
- Launcher `--prepare`: the wrong-disc path returns `2`
  ([launcher.py](../tools/launcher.py#L1099-L1105)); return `3`. Missing file or
  unsupported extension can be `4` (disc not usable) if we want a separate
  sentence; otherwise leave it at `2`.
- Launcher `--play`: missing disc / missing engine currently `2`
  ([launcher.py](../tools/launcher.py#L1118-L1145)); use `4` for a missing disc and
  `5` for a missing game build if we want the precision, or keep `2` for
  "setup".
- `describe_exit()` ([launcher.py](../tools/launcher.py#L1160-L1193)) and the
  manifest's `exit_codes` ([recomplauncher.json](../recomplauncher.json#L247-L249))
  gain the new sentences.

A minimal contract is enough: `3` = the disc was refused, `2` = everything
else. That gives the reviewer the specific message they asked for without
inventing a taxonomy.

**Estimate.** **XS–S**, ≈0.5–1 day including the manifest, the exit-name table
and a `--selftest` check.

**Verdict.** Do it with the next release. It is a small, player-visible
improvement.

## 9. Release naming (small, no player impact)

**What they said.** `-win64.zip` is recognised by the launcher, but
`-Windows-x64.zip` is the recommended spelling.

**What it means.** The current asset is
`DraconusRecomp-1.2.5-win64.zip`; the recommended form is
`DraconusRecomp-1.2.5-Windows-x64.zip`. The launcher's updater scores
`windows`/`win` and `x64`/`win64` equally
([launcher.py](../tools/launcher.py#L310-L334)), so nothing breaks. The gain is
consistency with the "one file per system" rule and a clean name when a Linux
or macOS asset is added later.

**Feasibility.** Trivial. There is no CI; the zip is uploaded by hand. Rename
at the next release, update the updater's self-test sample from `win64` to the
new spelling ([launcher.py](../tools/launcher.py#L2617-L2625)), and mention it in
the release notes. The symbols zip keeps its name.

**Estimate.** **XS**, <1 hour plus the re-upload.

**Verdict.** Do it at the next release, not as a separate release.

## Suggested sequencing

| Batch | Items | Why now | Cost |
|---|---|---|---|
| **A. Next release** | #5 quit, #6 Big Picture, #8 exit codes, #9 naming | Low risk, immediate player value, no data migration | ≈1 week |
| **B. Next minor** | #1 data root + #7 portable.txt | Best value; makes backup, portable copies and Linux paths coherent | ≈1–2 weeks |
| **C. Upstream** | #4 disc check request | The fix is on RecompLauncher's side; we supply the CHD SHA-1 and IP.BIN offsets | ≈1 day of our time |
| **D. After M7** | #2 achievements | The list needs verified story completion and stable state addresses | L |
| **E. After a Proton test** | #3 native Linux, if warranted | Avoid an L port before the cheap experiment | S–M test, then L |

#1 should come before #2 (so the achievement save-loaded hook and the VMU path
are stable) and before #3 (so Linux uses the same data-root design).

## What I would not do

- **No fake `check.ids` / `check.iso9660`.** A check that cannot read a CHD will
  either do nothing or reject valid copies; `prepare` is the honest verifier
  until RecompLauncher reads CHD/IP.BIN.
- **No data move without migration.** The VMU is the player's progress; copy it,
  keep the old tree for a release, and test an upgrade from 1.2.5.
- **No achievements before M7.** The list would be a guess, and Beaten/Mastered
  cannot be claimed without the credits.
- **No native Linux port before the Proton test.** The test is days; the port
  is weeks, and it may not be needed for Deck players.
- **No Big Picture override written into `launcher.json`.** Force the launch
  mode, not the player's saved choice.

## Open questions for RecompLauncher

1. Can `check` gain a CHD v5 raw-SHA-1 field? The supported value is
   `fd66b0a377fa44672224b37d61c98b969e851578`; it needs no decompression.
2. Can `copy_id` gain a Dreamcast branch reading IP.BIN (`F888` / `T-40203N`),
   and can the catalog carry those as `copy_ids` for auto-find?
3. Does the achievement list tooling accept Dreamcast guest addresses
   (`0x8C000000`-based), and is a memory-only list acceptable for this title?
4. Is a Windows build through Proton a supported path for this game on Linux,
   and how should the release be named/listed if it is?

## Sources

- RecompLauncher developer guide: <https://github.com/elripalda/RecompLauncher/blob/main/docs/DEVELOPERS.md>
  (data, Big Picture, exit codes, portable.txt, release naming).
- RecompLauncher schema: <https://recomplauncher.com/schema/recomplauncher.json>.
- Recomp Achievements: <https://github.com/elripalda/RecompAchievements>
  (README and `docs/adding-it.md`).
- This tree: [recomplauncher.json](../recomplauncher.json),
  [tools/launcher.py](../tools/launcher.py),
  [engine/runtime/boot/boot_main.cpp](../engine/runtime/boot/boot_main.cpp),
  [engine/render/src/vk/window.cpp](../engine/render/src/vk/window.cpp),
  [engine/render/src/input_menu.cpp](../engine/render/src/input_menu.cpp),
  [tools/vmu.py](../tools/vmu.py),
  [tools/draconus-disc/dracdisc/known.py](../tools/draconus-disc/dracdisc/known.py),
  [tools/draconus-disc/dracdisc/chd.py](../tools/draconus-disc/dracdisc/chd.py).
