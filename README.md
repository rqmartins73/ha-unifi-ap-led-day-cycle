# UniFi AP LED day cycle

A Home Assistant automation blueprint that changes the LED colour and brightness of UniFi access points through the day and turns the LEDs off at night.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Frqmartins73%2Fha-unifi-ap-led-day-cycle%2Fblob%2Fmain%2Funifi_ap_led_day_cycle.yaml)

## What it does

The day is split into six periods. Each lit period has its own colour and brightness.

| Period | From | To | Default |
|---|---|---|---|
| Morning | sunrise | "Day starts at" | green, 4 % |
| Day | "Day starts at" | a chosen time before sunset | blue, 100 % |
| Afternoon | a chosen time before sunset | sunset | orange, 100 % |
| Evening | sunset | "Dim at" | red, 100 % |
| Late evening | "Dim at" | "Turn off at" | red, 4 % |
| Night | "Turn off at" | sunrise | off |

The automation works out the current period from the clock and the sun every time it runs. It does not depend on which trigger fired, so:

- after a Home Assistant restart it applies the right state (it also triggers on start);
- a trigger missed while Home Assistant was down does not leave the LEDs in the wrong state;
- running the automation by hand puts every LED back where it should be.

Some access points can be kept off during the morning period, for example one next to a bedroom.

## Requirements

- Home Assistant 2024.10 or later.
- The [UniFi Network](https://www.home-assistant.io/integrations/unifi/) integration, with the LED light entity of each access point enabled. These are `light` entities with RGB colour and brightness, available for access points that have an RGB LED.

Tested on four U6 LR access points (firmware 8.9.3) with UniFi Network 11.1.65 and Home Assistant 2026.12.

**Check before importing:** in Developer tools → States, open the LED light of your access point and look at `supported_color_modes`. This blueprint needs `rgb`. Reports so far:

| Access point | `supported_color_modes` |
|---|---|
| U6 LR (model UALR6v2, board revision 19) | `rgb` |
| U6 Pro (board revision 50) | `onoff` |
| U7 Pro (board revision 13) | `onoff` |
| UAL6 (hardware 15), U7MP (hardware 18), UHDIW (hardware 14) | `onoff` |

So far the U6 LR is the only model reported with colour.

## Inputs

| Input | What it is |
|---|---|
| AP LED lights | The LED light entity of each access point to control |
| LEDs that stay off in the morning | Optional; access points whose LED stays off from sunrise until the day period |
| Day starts at | End of the morning period (default 11:00) |
| Afternoon starts | How long before sunset the afternoon colour begins (default 2 hours) |
| Dim at | Start of the late evening period; must be before midnight (default 21:30) |
| Turn off at | Start of the night; may be after midnight (default 02:00) |
| Colour and brightness | One colour and one brightness (percent) for each of the five lit periods |

## Notes from testing

- **Colours.** Pure, saturated colours look best on these LEDs. Pastel or mixed values tend to look washed out or greenish. Values that worked well on the U6 LR:

  | Colour | RGB |
  |---|---|
  | Red | 255, 0, 0 |
  | Orange | 255, 40, 0 |
  | Yellow | 255, 100, 0 |
  | Green | 0, 255, 0 |
  | Cyan | 0, 180, 255 |
  | Blue | 0, 0, 255 |
  | Purple | 101, 8, 255 |
  | Pink | 225, 0, 255 |

  On screen the orange looks red-orange and the yellow looks orange; on the access point they come out orange and yellow.
- **Delay.** A change takes 5 to 12 seconds to show on the access point, because it goes through the UniFi controller.
- **Colour and brightness together.** The blueprint always sends both in the same call. In testing, sending only one of them sometimes reached the access point with a stale value of the other.
- **Brightness.** The controller stores brightness in whole percent, so the blueprint asks for a percentage.
- **Wi-Fi.** In a test of 21 LED changes on three access points, none of 1,765 pings to five Wi-Fi clients was lost.

## Limitations

- The six periods are fixed. To use fewer, give neighbouring periods the same colour and brightness.
- The night period is always off.
- "Dim at" must be before midnight.

## Installing by hand

Copy `unifi_ap_led_day_cycle.yaml` to `config/blueprints/automation/` on your Home Assistant, reload automations, and create an automation from the blueprint.

## Licence

MIT. See [LICENSE](LICENSE).
