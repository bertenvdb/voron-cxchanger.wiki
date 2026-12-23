# Changelog

## 2026-12-23

- Four tools first, eight later. The bill of materials has a quantity column for each.
- Docks: taken from CxChanger for RatRig (CC BY-NC 4.0), replacing the own dock plate.
- One enclosure (controller assembly) replaces the rear wall panel and the fanny pack. It holds one Chameleon X5 and has room for eight modified Mellow MDM filament sensors, instead of Omron D2F switches.
- The CNC head parts and the extruder motor are ordered. The crossbar parts are in hand.
- Removed the rear docks option, the own dock plate and the CAN link between two tool controllers from the bill of materials.

## 2026-12-14

- Eight tools and eight docks instead of six.
- Measurements and checks from a frame, gantry and top hat CAD model added under `builds/bertenvdb/design`.
- Crossbar: front idlers based on the "Chunky Alpaca" tensioners with a crossbar adapter replace the minimal3dp rail supports. Meshes in `stl/crossbar` (CC BY 4.0).
- Removed the test coupons in `stl/coupons`.
- Dock: own plate for eight stations, derived from a CxChanger dock remix; bottom part still to be drawn.
- Removed the minimal3dp two-station module, the front rail supports and the upstream 4-station dock.
- Tool electronics: two Chameleon X5 boards, one USB and one 24 V cable to the fanny pack.
- Power supply: LRS-600-24.

## 2026-12-13

### Plan change

- Docks move from the rear to the front, on a 2020 crossbar on the gantry. Stock XY joints stay. The rear layout is parked in `alternatives/rear-docks`.
- Six tools instead of five.
- Added the front rail supports and fit coupon from minimal3dp/m3dp-changer (GPL-3.0).
- Toolhead umbilical: past the rear right A/B drive and through the Z chain, in one piece.
- ECAS04 proposed for the tube coupling on the modules.
- New open points: X carriage and probe, sixth heater channel, 24 V supply.

### Before the plan change

- Filament sensors specified: Omron D2F microswitch with bearing ball.
- Repository published. Reference design and personal build logs separated; documentation moved to the wiki.
- Rear wall panel: PC4-M6 and cable holes only, no electrical connectors.
- Added the fanny pack concept: Chameleon X5, five filament sensors, XT60 and USB-C.
- Agreed build order: prove the new head at the front before converting the gantry.

## 2026-12-12

- Collected CAD, meshes and reference configuration from three GPL-3.0 sources.
- Translated Chinese names inside the STEP files and the current `toolchange.cfg` into English (geometry and code unchanged).
- Exported the part cooling duct from the head assembly.
- First BOM and print list.
