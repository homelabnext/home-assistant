# HomeLabNext – Morning & Evening Cover Control

Daily opening and closing control for Home Assistant covers.

🇩🇪 **[Deutsche Schritt-für-Schritt-Anleitung](ANLEITUNG.md)**

[![Open your Home Assistant instance and import this blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fhomelabnext%2Fhome-assistant%2Fmain%2Fblueprints%2Fautomation%2Fmorning_evening_cover_control%2Fmorning_evening_cover_control.yaml)

## Quick start

1. Import the blueprint with the button above.
2. Optional: create a toggle helper such as `Christmas season`.
3. Create an automation from the blueprint and select your cover. For late closing, also select the toggle as **Late evening helper**.
4. Create one automation per cover.

## What is required?

Only one input is mandatory:

- **Cover** – the cover / roller shutter controlled by this automation.

All helpers are optional.

## Optional helpers

| Helper | Required? | Purpose |
|---|---|---|
| Day Mode (`input_boolean`) | No | Connects this cover to Adaptive Solar Shading |
| Debug status (`input_text`) | No | Shows readable automation status |
| Manual override (`input_boolean`) | No | Suppresses automatic movement, including recovery after reloads/restarts. Can be activated by HA UI actions or selected wall switch inputs. |
| Vacation mode (`input_boolean`) | No | Enables the separate vacation schedule |
| Window / door contacts (`binary_sensor`) | No | Delays evening closing while a contact is open |
| Late evening (`input_boolean`) | No | While ON, closes at a fixed late time instead of sunset, e.g. during the Christmas lights season |

## Manual override from a wall switch

Select the Shelly input entity that belongs to the physical wall switch. Depending on
the Shelly input configuration, this is either an `event` entity (Input Mode
`Button`) or a `binary_sensor` (Input Mode `Switch`). The selected input sets
the Manual Override helper, so automatic recovery does not close the cover again.

## Late evening closing (e.g. Christmas lights)

Select an `input_boolean` such as "Christmas season" as **Late evening helper** and set
the **Late evening time** (default 22:00). While the helper is ON, the cover ignores
sunset and the weekday/weekend evening times and closes at the late evening time every
day. Turn the helper OFF again after the season. Vacation mode still takes precedence.
Several covers can share the same helper.

## Using it with Adaptive Solar Shading

The two blueprints can be used independently.

If the same cover also uses **HomeLabNext Adaptive Solar Shading**, create/select one Day Mode helper for that cover and use the **same helper in both blueprint instances**.

Example:

```text
Morning & Evening Cover Control
Morning opening
→ Day Mode ON
→ Adaptive Solar Shading may control the cover during daytime

Evening
→ Day Mode OFF
→ Morning & Evening Cover Control closes the cover
```

For covers that **do not use solar shading**, leave **Day Mode helper empty**. No `shading_active`, Solar Shading debug, Lux sensor or other Solar Shading-specific helper is needed.

If different covers have different schedules, use one Day Mode helper per cover.

## Import

View on GitHub:

`https://github.com/homelabnext/home-assistant/blob/main/blueprints/automation/morning_evening_cover_control/morning_evening_cover_control.yaml`

Raw import URL:

`https://raw.githubusercontent.com/homelabnext/home-assistant/main/blueprints/automation/morning_evening_cover_control/morning_evening_cover_control.yaml`

## Version

v0.1.9
