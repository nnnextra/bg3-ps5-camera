# bg3-ps5-camera — camera helpers for Baldur's Gate 3 on PS5

A small library of PS5-specific camera knowledge and helpers for Baldur's Gate 3 (`PPSA14002` v01.800.905). It lets a
mod read where the camera is and change how it behaves, and — most usefully — ask the game **"how high is the floor
at this spot?"**, which the PC version of the game exposes as `GetFloorLevel` but the PS5 version doesn't.

> Standalone copy extracted from [ttpc-ps5 (True Third-Person Camera for Baldur's Gate 3 PS5)](https://github.com/nnnextra/ttpc-ps5).
> The mod is the working reference for installing the camera hooks and using the floor query.

## What it lets you do

- **Read the camera:** where it's orbiting (root position), which way it points (rotation), how far away it is (zoom),
  its pitch, and whether it's in close view / combat / other modes.
- **Change the camera's settings:** zoom limits, FOV, vertical/horizontal offset, pitch limits — the same values the
  game's camera definitions hold.
- **Find the floor height at any position** (`ttpc_cam_floor_query`): the PS5 replacement for `GetFloorLevel`. It
  sweeps a tiny invisible ball downward through the game's own collision system and returns the height of the first
  solid, upward-facing surface it hits.
- **Keep the camera above the floor** (`ttpc_cam_floor_clip_at`): when looking up would push the camera underground,
  it shortens the camera distance step by step until the camera is 0.1 m above the floor — the same idea as the PC
  mod's "AdjustCameraZoomForPitch".

## Good to know first

- **Exact game version only:** the addresses/offsets are for **Baldur's Gate 3 `PPSA14002` v01.800.905** on
  **jailbroken PS5 firmware 14.42**. Game updates move the code — re-check the offsets (see "Technical details").
- **This is building blocks, not a finished mod.** You need a PS5 plugin project (see
  [ps5-mod-kit](https://github.com/nnnextra/ps5-mod-kit)) and some C++/reverse-engineering comfort. The
  [ttpc-ps5 repo](https://github.com/nnnextra/ttpc-ps5) shows the complete hook installation and usage.
- No game files are included or needed beyond your own game.

## What's in the box

| file | what it is |
|---|---|
| `include/bg3ps5_camera.h` | the camera addresses/offsets for `PPSA14002` v01.800.905 and the function declarations |
| `src/bg3ps5_camera.cpp` | the implementation of the floor query and floor-clip helpers |
| `include/ps5kit_mem.h` | small memory read/write helpers (also in ps5-mod-kit) |
| `include/camera_math.h` | camera math helpers, including `FloorClipNextZoom` (from the ttpc-ps5 core) |

To use it, add `src/bg3ps5_camera.cpp` to your plugin build and compile with `-Iinclude`.

## Using the floor query / floor clip

**1. Hook the game's camera query helper once at startup** (`0x38C3BD0`). The mod does this in
`ps5/ttpc/main.cpp` (search for `cam query hook`): it copies the 20-byte function prologue into a trampoline, patches
the entry to `ttpc_cam_hook_query`, and registers the trampoline:

```c
static unsigned char tramp[64] __attribute__((aligned(64)));
memcpy(tramp, (const void *)entry, 20);                 // entry = g_base + 0x38C3BD0
ps5kit_emit_abs_jmp(tramp + 20, entry + 20);
ttpc_cam_set_query_trampoline(tramp);
unsigned char patch[14]; memset(patch, 0x90, 14);
ps5kit_emit_abs_jmp(patch, (uint64_t)&ttpc_cam_hook_query);
memcpy((void *)entry, patch, 14);
```

After that, the library has the context pointers it needs and the floor query works.

**2. Ask for the floor height anywhere:**

```c
float floor_y;
if (ttpc_cam_floor_query(x, y_start, z, /*depth=*/120.f, /*ball radius=*/0.05f, &floor_y)) {
    // floor_y = height of the floor surface at (x, z)
}
```

Start `y_start` a little above the place you're curious about (the library always prefers to start above both the
camera and the character so it sees the walking surface, not terrain hidden beneath it).

**3. Keep a camera above the floor:**

```c
ttpc_cam_floor_clip_t r;
ttpc_cam_floor_clip_at(camera_object, current_zoom, &r);
if (r.clipped) write_current_zoom(r.z);   // r.z is the safe zoom; never increases the zoom
```

Call it inside the camera update after the zoom has been chosen and before the camera's final position is computed
(ttpc-ps5 uses a mid-function hook at `0x38BA9C1`).

## Technical details

- **Hook entry points:** `UpdateCamera 0x38B22D0`, `CalculateCameraPitch 0x38E1210`, `SetDefaultZoom 0x387D5C0`,
  camera query helper `0x38C3BD0`.
- **`CameraObject` fields:** root `0x18`, desired root `0x24`, unknown root B `0x48` (the orbit centre used for the
  final position), current zoom A/B `0x54`/`0x58`, desired zoom `0x5C`, collision-limited zoom pair `0x64`/`0x68`,
  rotation `0x70..0x78`, flags `0xA8`, rotation speed `0xC0`, **position zoom `0x15C`** (`prevZoom_15C`: the value the
  native position formula `root + rotation × zoom` actually reads), current zoom `0x160`, pitch `0x164`.
- **`CameraDefinition` fields** (base = camera singleton + `0x834` exploration / `0x9C8` combat / `0xCF0` alt):
  max/min zoom `0x28`/`0x2C`, FOVs `0x84`/`0x88`/`0x8C`/`0x90`, horizontal/vertical offset `0x64`/`0x68`, pitch
  speeds `0x48`/`0xF0`/`0xF4`.
- **The camera query helper `0x38C3BD0`** takes an output struct (`+0x00` normal, `+0x0C` contact point, `+0x18` hit
  fraction, `0x7F7FFFFF` = no hit), a collision filter context, the collision world object, `from` and `to` vectors
  (`to` is an offset added to `from`), a flag and a sphere radius. The library's hook caches the filter/world pointers
  from the game's own calls.
- **How the offsets were found:** see `docs/PORT_STATUS.md` (v0.9x–v1.0x entries) and `docs/GATE1_FINDINGS.md` in the
  [ttpc-ps5 repo](https://github.com/nnnextra/ttpc-ps5).

## Credits & license

GPL-3.0-or-later (see `COPYING`, `THIRD_PARTY_NOTICES.md`). Built on knowledge from
[True Third-Person Camera](https://github.com/TheRelysia/BG3-True-Third-Person-Camera) by Relysia and
[Native Camera Tweaks](https://github.com/ersh1/BG3_NativeCameraTweaks) by Ershin (both GPL-3.0).
