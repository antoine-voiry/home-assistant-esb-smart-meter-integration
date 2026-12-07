# Cost tracking and tariff bands

Back to the [README](../README.md).

Add one **tariff period** per price change: **Settings** → **Devices & Services** →
**ESB Smart Meter** → **Add tariff period**. Until you add one, the cost statistics stay
empty and **Settings** → **Repairs** shows a notice saying so; ignore it if you don't need costs.

1. Pick **SSE Airtricity smart**, **Bord Gáis Energy smart** or **Custom**. Presets
   fill in example rates from October 2026 and the usual bands (night 23:00–08:00,
   peak 17:00–19:00). **Check the rates against your bill** — they depend on your
   discount, and suppliers change prices often.
2. Set the **start date** and rates. Rates include VAT, as on your bill.
   If your plan has an extra cheap window every day, such as an EV night rate
   (for example 02:00–05:00), fill in the optional **EV / boost rate** and its hours.
   All usage in that window is costed at that rate, ahead of the night and peak rates.
3. When prices change, add another period starting on the change date. Each hour is
   costed with the period in force on that day; hours before your first period get no cost.

Editing, adding or removing a period re-costs all imported history right away, from the data already downloaded: there is no new ESB login or download.
If a change leaves hours with no period (for example you move the first period's
start date later, or remove every period), those hours go back to no cost. ESB only
provides about two years of readings, so hours older than ESB's ~2-year window keep
the costs they had.

Hourly cost = kWh × band rate + standing charge ÷ 24. The PSO levy isn't included.
Export credit = exported kWh × export rate.

## Usage and cost by tariff band

The integration also splits usage and cost by the band each hour is billed in: **Day**, **Night**,
**Peak** and **EV / boost**, plus the **Standing charge** on its own. Together they add up to the
Usage and Usage cost statistics for the downloaded history (about two years). Hours before your
first tariff period have no cost and count as Day. Night or peak hours priced at the day rate count
as Day too, so a flat (24-hour) plan is all Day and a plan without a peak rate shows no Peak.

To see the split on the Energy dashboard, add one grid connection per band in place of the single
Usage one:

| Grid connection | Energy statistic | Cost statistic |
|---|---|---|
| Day | `… Usage Day` | `… Usage cost Day` |
| Night | `… Usage Night` | `… Usage cost Night` |
| Peak | `… Usage Peak` | `… Usage cost Peak` |
| EV / boost | `… Usage EV / boost` | `… Usage cost EV / boost` |
| Standing charge | `… Standing charge (0 kWh)` | `… Standing charge` |

The dashboard then colours the hourly bars by band and lists kWh and € per band in its totals.

| A week | One day (hourly) |
|---|---|
| ![Energy dashboard: a week split into EV window, night, day and peak, with kWh and cost per band](images/band-breakdown-week.png) | ![Energy dashboard: one day's hourly bars coloured by tariff band](images/band-breakdown-day.png) |

*Example data, with the colour theme below.*
The standing charge has a zero-kWh energy statistic only because the dashboard lists a grid
connection only when it has one. The entities behind these statistics are hidden by default.

The dashboard colours the grid connections as shades of one colour, which are hard to tell apart.
A theme can give each one its own colour, by its position in the Energy settings (0 = first).
For example, the colours of ESB Networks' own consumption chart, plus purple for an EV window:

```yaml
# configuration.yaml: frontend: themes: !include_dir_merge_named themes
# themes/esb_energy.yaml, then pick the theme in your profile (or run frontend.set_theme)
ESB Energy:
  energy-grid-consumption-color-0: "#7a007a"   # EV / boost
  energy-grid-consumption-color-1: "#001a4d"   # Night
  energy-grid-consumption-color-2: "#1a8cff"   # Day
  energy-grid-consumption-color-3: "#bb0000"   # Peak
  energy-grid-consumption-color-4: "#9e9e9e"   # Standing charge
```

The bars are filled at half opacity, so these are deeper than the colours you will see.

## Current tariff band

The **Tariff band** sensor (`sensor.esb_electricity_tariff_band`) shows the band billed right now:
**Day**, **Night**, **Peak** or **EV / boost** (states `day`, `night`, `peak` and `boost`), with
that band's €/kWh import rate in its `rate` attribute. It uses the same bands as the split above:
the EV / boost window applies every day, ahead of the night and peak rates, and is never shown
without an EV / boost rate. Night or peak hours priced at the day rate count as Day, and a
weekday-only peak counts as Day at weekends. Before your first tariff period, the state is unknown.

The state changes on the hour, and right away when you add, edit or remove a tariff period.

Use it to run things in the cheap hours. During an EV / boost window the state is `boost`, not
`night`, so check for both:

```yaml
# configuration.yaml
template:
  - binary_sensor:
      - name: "Cheap electricity"
        state: "{{ states('sensor.esb_electricity_tariff_band') in ['night', 'boost'] }}"
```

To show the current rate as a sensor of its own, for example on a dashboard card:

```yaml
# configuration.yaml
template:
  - sensor:
      - name: "Electricity import rate"
        unit_of_measurement: "€/kWh"
        state: "{{ state_attr('sensor.esb_electricity_tariff_band', 'rate') }}"
        availability: "{{ state_attr('sensor.esb_electricity_tariff_band', 'rate') is not none }}"
```
