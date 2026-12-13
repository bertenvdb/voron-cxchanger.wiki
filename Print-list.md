# Print list

Material: ASA or ABS. Upstream settings: 4 walls, 60 % infill. None of these parts has been printed and verified for this project. Files are in [`stl`](https://github.com/bertenvdb/voron-cxchanger/tree/main/stl).

## Print now (fit tests, one each)

| File | Qty | Purpose |
|---|---:|---|
| `coupons/insert-coupon-4p3.stl` … `4p7.stl` | 1 | Pick the bore for your M3 heat-set inserts |
| `hotend-module/hotend-holder.stl` | 1 | Fit reference for the coupling. The five final modules are the [USB-C version](USB-C-hotend-module) |

## Print when the CNC kit is in

| File | Qty | Remarks |
|---|---:|---|
| `toolhead/part-cooling-duct.stl` | 1 | Contains a second 0.4 mm body (28.6 x 17 mm), probably a bridging layer; check in the slicer. The Cartographer mount may force changes |
| USB-C hotend module (external download) | 1, then 4 | Build and test one before printing the rest |

## Test pieces only, do not print five

The dock parts are a **front** dock for the plain hotend holder. Use them to learn the latch, not as the final dock.

| File | Qty | Remarks |
|---|---:|---|
| `dock/two-station-dock.stl` | 1 | 34 mm pitch; the USB-C module may not fit |
| `dock/fan-retainer-left.stl`, `-middle`, `-right` | 1 | Retain the dock fans |
| `coupons/2510-cage-fit-coupon.stl` | 1 | Fit of your 2510 fans |
| `coupons/raised-2020-saddle-fit-coupon.stl` | 1 | Fit on your 2020 extrusion |

## Not ready to print

| File | Remarks |
|---|---|
| `gantry-rear/rear-printed-parts.stl` | 15 unlabelled bodies plus some mesh debris; one body (24 x 27.5 x 5 mm) is not watertight. Sort out which ones the CNC plates replace first |

## Still to be designed

- Rear docks (5 stations)
- Cartographer mount
- Toolboard mount
- Top hat rear panel
- Fanny pack
