# Machine bar card

A [Kiosk Satellite](https://kiosksatellite.com) native dashboard card: a slim progress bar for a washing machine, a tumble dryer or a dishwasher, drawn like the machines card of the navbar-lite dashboard.

## What it shows

- **Washing machine**: a percent bar from the cycle time sensors (`remaining_time` / `initial_time`, "h:mm:ss"), "Falta 1h 04m" on the left and "termina HH:MM" on the right.
- **Tumble dryer**: a full activity bar while it runs, "A secar" on the left.
- **Dishwasher**: a full activity bar while it runs, "A lavar" on the left and "faltam 1h 20m" on the right when the remaining time is known.

## Installation

1. Open **Settings > Plugin Manager** in Kiosk Satellite and turn on **Enable Plugins**.
2. Choose **Add plugin**, paste this repository URL and choose **Preview**.
3. Choose **Trust and install** and enable the plugin.

Then add a **Machine bar** card on a native dashboard and pick the machine.

## Entities

- Washing machine: `sensor.maquina_de_lavar_remaining_time`, `sensor.maquina_de_lavar_initial_time`, `sensor.maquina_de_lavar_tempo_restante`
- Tumble dryer: none (activity bar)
- Dishwasher: `sensor.262040629801003739_bsh_common_option_remainingprogramtime`

The card only draws; hide it with the dashboard's Visibility settings while the machine is off.

## Install from the built package

The plugin has no code: the package is the manifest, the license and the card template. To install it
without a release, use **Developer Tools > Install from ZIP** in Plugin Manager and pick
`dist/ks-machine-bar-0.1.1.zip`. The release workflow (`.github/workflows/release.yml`, not committed)
builds the same package with the Kiosk Satellite SDK.
