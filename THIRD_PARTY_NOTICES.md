# Third-party notices

`bg3-ps5-camera` is part of the [ttpc-ps5](https://github.com/nnnextra/ttpc-ps5) project, released under
GPL-3.0-or-later. No game code or game assets are included.

| component | author / source | license | how it is used |
|---|---|---|---|
| **True Third-Person Camera** | Relysia — https://github.com/TheRelysia/BG3-True-Third-Person-Camera | GPL-3.0-or-later | The floor-clip algorithm (`AdjustCameraZoomForPitch` loop in `ttpc_cam_floor_clip_at`) and camera-behaviour concepts are ported from this PC mod. |
| **Native Camera Tweaks** | Ershin — https://github.com/ersh1/BG3_NativeCameraTweaks | GPL-3.0 | Upstream dependency of True Third-Person Camera; the same floor-clip algorithm and pitch/camera concepts originate here. No source is vendored. |
| **bg3se / bg3le** | Norbyte / Lenon Kitchens | Commons Clause / MIT | Documentation reference only for struct layouts; no code is included. |

License text: `COPYING` (GPL-3.0).
