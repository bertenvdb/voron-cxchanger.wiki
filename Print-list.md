# Print list

Material: ASA or ABS. Upstream settings: 4 walls, 60 % infill. None of these parts has been printed and verified for this project. Files are in [`stl`](https://github.com/bertenvdb/voron-cxchanger/tree/main/stl).

## Print now (fit tests, one each)

| File | Qty | Purpose |
|---|---:|---|
| `coupons/insert-coupon-4p3.stl` … `4p7.stl` | 1 | Pick the bore for your M3 heat-set inserts |
| `hotend-module/hotend-holder.stl` | 1 | Fit reference for the coupling. The six final modules are the [USB-C version](USB-C-hotend-module) |
| `coupons/front-gantry-fit-coupon.stl` | 1 | Screw stack and Z belt fork of the front rail supports |
| `coupons/raised-2020-saddle-fit-coupon.stl` | 1 | Fit on your 2020 extrusion |
| `coupons/2510-cage-fit-coupon.stl` | 1 | Fit of your 2510 fans |

## Print when the CNC kit is in

| File | Qty | Remarks |
|---|---:|---|
| `toolhead/part-cooling-duct.stl` | 1 | Contains a second 0.4 mm body (28.6 x 17 mm), probably a bridging layer; check in the slicer. The carriage and probe choice may force changes |
| USB-C hotend module (external download) | 1, then 5 | Build and test one before printing the rest |

## Print after the fit coupon fits and the X carriage is decided

| File | Qty | Remarks |
|---|---:|---|
| `dock/front-rail-support-left.stl` | 1 | Slicer supports needed under the raised arms |
| `dock/front-rail-support-right.stl` | 1 | |

## Test pieces only, do not print six

These dock parts are for the plain hotend holder. Use them to learn the latch, not as the final dock.

| File | Qty | Remarks |
|---|---:|---|
| `dock/two-station-dock.stl` | 1 | 34 mm pitch; the USB-C module may not fit |
| `dock/fan-retainer-left.stl`, `-middle`, `-right` | 1 | Retain the dock fans |

## Still to be designed

- Dock station for the USB-C module (6x)
- X carriage with Cartographer mount (unless TAP is kept)
- Toolboard mount
- Top hat rear panel
- Fanny pack
