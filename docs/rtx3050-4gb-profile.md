# RTX 3050 4 GB / 16 GB RAM low-memory profile

This is a conservative configuration profile for LARP on a laptop with an
**RTX 3050 4 GB** and **16 GB system RAM**. It is intended to reduce texture
residency pressure and avoid spending memory on optional features. It does
not make a GPU below the project's documented 6 GB tier meet that tier, and
it does not guarantee a stable frame rate.

## Recommended starting point

Use the **Series S** launcher. In the package's `options.ini`, set:

```ini
stream_budget = 1000
```

This is a deliberately conservative starting value in MB for the title's
streamed textures and geometry. If the world streams slowly or looks too
coarse, raise it in small steps; if the performance overlay shows sustained
VRAM pressure, lower it carefully. It is not a hard limit on all GPU memory.

In the in-game **F10** settings menu, start with:

| Setting | Value | Reason |
|---|---:|---|
| Resolution | 1280x720 | Keeps render targets and bandwidth down |
| Upscaler | DLSS | Uses the RTX 3050's supported NVIDIA upscaler |
| Upscaler mode | Performance | Reduces internal render resolution |
| Texture detail | 2 levels down | Reduces streamed texture residency |
| Frame generation | Optional: Off initially; test On separately | May improve perceived smoothness, but can add VRAM use, latency or artifacts |
| Frame rate cap | 32 | Leaves room for RTSS to enforce the final 30 FPS cap |

**Frame generation is optional.** First test the profile with it Off. Once
the game is stable, try the existing in-game F10 frame-generation toggle if
your LARP build exposes it. Compare frame pacing, input feel and the F9
memory readings in the same scene. Keep it enabled only if it works cleanly
and does not cause sustained VRAM pressure, stutter or visual artifacts.
This guide does not assume that Cyberpunk's frame-generation mod is
compatible with LARP; do not copy that mod's DLLs into LARP.

Choose **32** under F10 → Frame-rate cap (the beta adds 32 as a selectable
runtime option), then set RTSS to **30 FPS** for the actual limit. Keeping
LARP's own cap at 32 avoids having two limiters target the exact same frame
rate, which can sometimes make frame pacing less consistent.

These are starting settings, not a promise of a particular FPS. If image
quality is too soft, try 1664x936 or DLSS Balanced only after confirming the
VRAM row in LARP's F9 performance panel has headroom. Change one setting at
a time so you can tell what helped.

## NVIDIA and laptop setup

- In Windows **Settings → System → Display → Graphics**, set
  `Larp\bin\larp.exe` to **High performance** so the RTX 3050 is selected.
- Keep the laptop on a hard, unobstructed surface and use the Windows
  performance mode appropriate for gaming.
- Close browsers, launchers and other GPU-heavy applications before testing.
- Keep the shader and pipeline caches between runs. The first run after a
  cache clear or driver update can stutter while pipelines are rebuilt.
- Do not enable optional pipeline residency as a first troubleshooting step
  on a 16 GB RAM / 4 GB VRAM system. Test frame generation separately as
  described above rather than enabling multiple optional features at once.

## How to tune it

1. Start with the settings above and let initial shader compilation finish.
2. Play the same area for several minutes. Watch LARP's F9 overlay for
   dedicated VRAM use, system memory use, frame time and FPS.
3. If dedicated VRAM is consistently near its limit, reduce texture detail
   or stream budget before reducing unrelated CPU settings.
4. If VRAM has headroom but frame time is high, test a lower render mode or
   resolution. A lower stream budget will not fix a GPU-compute bottleneck.
5. If system RAM approaches capacity, close background applications. Do
   not enable graphics-pipeline residency: it trades RAM for fewer later
   pipeline hitches.

## Important limits

- LARP's documented lowest hardware tier is **6 GB VRAM**. A 4 GB RTX 3050
  is below that tier. Expect compromises, possible stutter, or failure in
  demanding scenes even with this profile.
- `--card-budget` is a soft accounting target used by LARP's memory
  management. It is **not** a hard VRAM allocation cap and cannot force
  every required resource to fit in 3 or 4 GB.
- `stream_budget` affects the title's streamed resources, not every render
  target, ray-tracing allocation, driver allocation or Windows desktop use.
- Do not apply NVIDIA's `nv-profile --mb 2048` or `--mb 1024` values by
  guessing. The shader-heap setting is a separate driver workaround, not a
  VRAM budget control. Use the value recommended for your actual LARP
  release and follow its NVIDIA setup guide.
- The 32 FPS menu choice changes the title's existing frame-rate target and
  game-clock step. It is intended as a pacing/thermal control, not a claim of
  higher peak FPS. No in-game measurements are available yet.

## Files changed in this branch

- `crates/larp-game/src/settings.rs`: adds a selectable 32 FPS cap and a
  regression test for the menu option.
- `docs/rtx3050-4gb-profile.md`: documents the new frame-rate choice and
  hardware-specific starting profile.

No game files, proprietary assets or binaries are included.
