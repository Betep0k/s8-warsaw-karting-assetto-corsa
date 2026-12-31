![S8 (Warsaw) Karting Track](images/banner.jpg)

# S8 (Warsaw) Karting Track – Assetto Corsa mod

A two-level indoor karting track from Nadarzyn, near Warsaw, Poland, with a matching electric rental kart. Made for training between real sessions at S8 Race.

**547 m lap · bridge and two ramps · 8 karts on the grid · AI racing · 2 timed sectors**

> Unofficial fan project, not affiliated with or endorsed by S8 Race, Sodi or Kunos Simulazioni.
> Status: **beta**. All pictures are offline renders of the mod's own models, not game screenshots.

[Download](#download) · [Track map](#track-map) · [Kart](#the-kart) · [Install](#install) · [Racing against bots](#racing-against-bots) · [Known limits](#known-limits)

## Download

| | File | Version | Contents |
|---|---|---|---|
| **Track** | [s8race_nadarzyn_v1.4.zip](builds/s8race_nadarzyn_v1.4.zip) | 1.4 | Track and the S8 Sectors app |
| **Kart** | [s8_ekart_senior_v2.6.zip](builds/s8_ekart_senior_v2.6.zip) | 2.6 | Kart and its force feedback script |

You need Assetto Corsa on PC and [Custom Shaders Patch](https://acstuff.ru/patch/). The track does not load without it.

## Track map

[![Track map with numbered corners](images/track-map.png)](images/track-map.png)

The purple part is the upper level. Numbers show the corners in driving order, and the dimmed ones pass under the bridge. `S1 | S2` marks where the second sector starts. The race grid is on the bridge.

![Driver's view on the straight after the start](images/cockpit.jpg)

The layout is rebuilt from onboard video, a published sketch and driver feedback. It is not a laser scan, and some straights may be longer than in the real hall.

## The kart

![The kart from six angles](images/kart.jpg)

| | |
|---|---|
| Motor | Electric, 10 hp |
| Weight | 186 kg, plus a 75 kg driver |
| Top speed | Limited to 60 km/h |
| Rear axle | Solid, with the brake on the rear only |
| Tyres | Need about two laps to warm up |
| Liveries | 20, numbered 1 to 20 |

- Motor and tyre sounds are synthesised and follow speed, slides and lock-ups.
- Steering is heavy at standstill, light at low speed, and shakes when the rear axle locks.

### Steering wheel display

![Three states of the display](images/display.png)

From left to right: slower than your best lap, a faster first sector, a new best lap. Yellow means slower and green means faster.

## Install

1. If you had an older version of the kart, delete `content/cars/s8_ekart_senior`.
2. Drag the track zip into Content Manager and confirm.
3. Unpack the kart zip into the `assettocorsa` folder, next to `acs.exe`.
4. In Content Manager open **Settings → Custom Shaders Patch → FFB Tweaks**. Enable the module, enable **Additional post-processing script** and choose **S8 Kart**.
5. Pick **S8 E-Kart Senior 2.6** and **S8 Race Nadarzyn (draft)**. Keep the automatic clutch on.

If the wheel feels empty while the kart stands still, the force feedback script is not running. On a strong direct drive base, lower `PARK` to 0.30 and `LOCK` to 0.08 at the top of `extension/lua/ffb-postprocess/s8-kart/ffb.lua`.

## Racing against bots

- Choose a race **by time**, not by laps. In lap races the game retires karts whose average speed is too low.
- Set AI strength to 95–100 %.
- You can race up to 7 opponents. Bots that stay stuck are put back on the racing line.

**Hit a wall?** Stop and hold the brake for about a second. `REVERSE` appears and the throttle drives backwards. Hold the brake again for `FORWARD`.

## Known limits

- The latest builds were checked with offline simulation and still need wide in-game testing.
- Grip is tuned by feel and was not measured on the real kart.
- The boost button of the real karts is not included.

Found a problem? Open an issue with your CSP version and `Documents/Assetto Corsa/logs/log.txt`.

## License

Free for non-commercial use under [CC BY-NC 4.0](LICENSE). You may use, share and modify the mod if you credit this repository and do not sell it or use it commercially.

Models, textures, sounds and scripts were made for this project. The license does not cover the S8 Race and Sodi names, which belong to their owners and only describe what the mod recreates. If you own one of them and want something changed, open an issue.
