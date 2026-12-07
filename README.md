# ESB Smart Meter for Home Assistant

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/custom-components/hacs)
[![GitHub Release](https://img.shields.io/github/release/antoine-voiry/home-assistant-esb-smart-meter-integration.svg)](https://github.com/antoine-voiry/home-assistant-esb-smart-meter-integration/releases)
[![License](https://img.shields.io/github/license/antoine-voiry/home-assistant-esb-smart-meter-integration.svg)](LICENSE)

**Get your ESB Networks smart meter readings, and what they cost, into the Home Assistant Energy dashboard.**

ESB Networks (Ireland) has no public API for households. This integration signs in to your
[ESB Networks account](https://myaccount.esbnetworks.ie/) the way you would, downloads your
half-hourly readings, and turns them into Home Assistant sensors and long-term statistics.

![Energy dashboard: a week split into EV window, night, day and peak, with kWh and cost per band](docs/images/band-breakdown-week.png)

- **Energy dashboard ready**: hourly import and export history at the real timestamps, including the roughly two years ESB keeps, even though the data arrives a day or two late
- **Real euro costs**: dated tariff periods with day, night, peak and EV / boost rates, a standing charge and an export rate. SSE Airtricity and Bord Gáis presets included
- **Cheap-rate automations**: a sensor for the tariff band you are billed in right now
- **Sixteen sensors** for usage and export today, this week, this month and rolling windows
- **Copes with ESB's CAPTCHA**: if ESB blocks the automatic login, paste in a browser session instead
- **Looks after itself**: retries, a re-authentication prompt when your password changes, and a redacted diagnostics download for bug reports

> **Unofficial.** Not affiliated with or endorsed by ESB Networks. It uses ESB's consumer web
> portal, which can change without notice. See [Known limitations](#known-limitations).

## Contents

[Requirements](#requirements) · [Install](#install) · [Set up](#set-up) · [What you get](#what-you-get) · [Energy dashboard](#use-it-in-the-energy-dashboard) · [Costs](#costs) · [How it works](#how-it-works) · [Known limitations](#known-limitations) · [Troubleshooting](#troubleshooting) · [Examples](#examples) · [Contributing](#contributing)

## Requirements

- Home Assistant **2025.11.0** or later
- An ESB Networks smart meter and an account at [myaccount.esbnetworks.ie](https://myaccount.esbnetworks.ie/) where you can already see your usage
- Your **MPRN**, the 11-digit meter number on your bill and in your ESB account
- Data starts appearing the day after your meter is installed

## Install

### HACS (recommended)

1. In HACS, open the **⋮** menu → **Custom repositories**.
2. Add `https://github.com/antoine-voiry/home-assistant-esb-smart-meter-integration` with category **Integration**.
3. Search for **ESB Smart Meter**, click **Download**, then restart Home Assistant.

### Manual

Download the latest [release](https://github.com/antoine-voiry/home-assistant-esb-smart-meter-integration/releases),
copy `custom_components/esb_smart_meter` into your Home Assistant `custom_components` folder, and restart.

## Set up

1. Go to **Settings** → **Devices & Services** → **Add integration** and pick **ESB Smart Meter**.
2. Enter your ESB **email**, **password** and **MPRN**.
3. Submit. The first login can take 30 to 60 seconds.

The first run downloads everything ESB provides (about two years) in the background, so history
fills in over a few minutes. After that the integration updates every 24 hours.

**If ESB shows a CAPTCHA** the automatic login fails. Log in with your browser and paste the
session into the integration. [Step-by-step guide](CAPTCHA-SETUP.md).

Want costs? Add a tariff period after setup, see [Costs](#costs).

## What you get

Everything sits under one device, **ESB Smart Meter (your MPRN)**. All energy sensors are in kWh.

| Sensors | Entity IDs |
|---|---|
| Usage windows | `sensor.esb_electricity_usage_` `today`, `last_24_hours`, `this_week`, `last_7_days`, `this_month`, `last_30_days` |
| Export windows | `sensor.esb_electricity_export_` the same six |
| Totals | `sensor.esb_electricity_usage_total`, `sensor.esb_electricity_export_total` |
| Euro totals | `sensor.esb_electricity_usage_cost_total`, `sensor.esb_electricity_export_credit_total` |
| Tariff band now | `sensor.esb_electricity_tariff_band`: `day`, `night`, `peak` or `boost`, with the €/kWh `rate` as an attribute |

Five **Diagnostic** sensors show whether things are healthy: `last_update`, `api_status`,
`data_age`, `circuit_breaker_status` and `session_confirmed` (all `sensor.esb_smart_meter_…`).

The window sensors move, so use them for cards and automations. For the Energy dashboard use the
statistics below.

## Use it in the Energy dashboard

The integration imports hourly statistics at their real timestamps, so the dashboard shows
accurate history despite ESB's delay. Four statistics per meter appear in the pickers:

- **ESB Smart Meter (MPRN) Usage**: energy imported (kWh)
- **ESB Smart Meter (MPRN) Export**: energy exported (kWh)
- **ESB Smart Meter (MPRN) Usage cost**: import cost (€, including standing charge)
- **ESB Smart Meter (MPRN) Export credit**: export earnings (€)

1. Go to **Settings** → **Dashboards** → **Energy** → **Edit Dashboard** → **Add grid connection**.
2. Set **Energy imported from grid** to **… Usage**, and **Energy exported to grid** to **… Export** if you export.
3. For costs choose **Use an entity tracking the total costs** → **… Usage cost**, and for export
   **Use an entity tracking the total received money** → **… Export credit**.

Don't use the window sensors here, as they cover moving periods. Set Home Assistant's currency to
**EUR** under **Settings** → **System** → **General** so costs show correctly.

## Costs

Add one **tariff period** per price change: **Settings** → **Devices & Services** → **ESB Smart
Meter** → **Add tariff period**. Pick **SSE Airtricity smart**, **Bord Gáis Energy smart** or
**Custom**, set the start date and your rates, and optionally an EV / boost window. The presets
hold example rates, so **check them against your bill**.

Editing a period re-costs all your history straight away, with no new ESB download.
Hourly cost = kWh × band rate + standing charge ÷ 24, and the PSO levy isn't included.

More in [docs/cost-tracking.md](docs/cost-tracking.md): splitting the dashboard by band
(Day / Night / Peak / EV), a colour theme, and using the tariff band sensor in automations.

## How it works

1. Logs in to the ESB portal (an eight-step flow with CSRF tokens and cookies).
2. Downloads your half-hourly readings as CSV and totals them for each sensor.
3. Imports hourly history into long-term statistics, and costs it with your tariff periods.
4. Repeats every 24 hours by default. You can change the interval under **Configure**.

ESB publishes data about once a day, usually overnight, so readings are normally **1 to 2 days
behind**. Network failures are retried 5 times, 2 minutes apart, and then tried again the next day.
After repeated login failures a circuit breaker backs off, and shows in a diagnostic sensor.

## Known limitations

- **Unofficial portal access.** ESB may change its login or downloads at any time and break this until it is updated.
- **CAPTCHA.** ESB can ask for one at login. The integration detects it, sends a notification, and lets you paste a browser session. See [CAPTCHA-SETUP.md](CAPTCHA-SETUP.md).
- **Data is 1 to 2 days old**, and ESB only provides about two years of readings.
- **First data** can take 24 to 48 hours after a new smart meter is installed.

**Keeping a session alive (optional).** ESB ends a session after 20 minutes unused, so with daily
updates each update normally logs in fresh. Under **Configure → Keep the ESB session alive** the
integration makes the small request an open ESB tab makes, every 9 minutes, so a pasted session
stays valid. It is off by default because it contacts ESB about 160 times a day. With it on,
`sensor.esb_smart_meter_session_confirmed` tells an automation whether the session is still alive.

## Troubleshooting

First look at **Settings** → **System** → **Logs** for messages containing `esb_smart_meter`.

| Problem | What to try |
|---|---|
| Integration won't load | Check you are on Home Assistant 2025.11.0 or later, then restart so dependencies install. |
| "Invalid credentials" | Log in at [myaccount.esbnetworks.ie](https://myaccount.esbnetworks.ie/) with the same details and check for stray spaces. The MPRN must be exactly 11 digits. |
| Changed your ESB password | Use the **Re-authenticate** prompt under **Devices & Services** (or **Repairs**). Polling stays stopped until you do. |
| Logs say `CAPTCHA detected` | ESB is blocking the automatic login. Paste a browser session, see [CAPTCHA-SETUP.md](CAPTCHA-SETUP.md). |
| Sensors unknown or unavailable | Give it 24 to 48 hours after setup, and check your usage is visible on the ESB website. |
| Stale data | Check the `data_age` and `api_status` diagnostic sensors, then look for errors in the logs. Restarting Home Assistant refreshes the cache. |
| Costs are empty | Add a tariff period, see [Costs](#costs). A notice under **Repairs** reminds you until you do. |

### Bug reports

Please include the Home Assistant and integration versions, and a **diagnostics file**: **Settings**
→ **Devices & Services** → **ESB Smart Meter** → **⋮** → **Download diagnostics**. Your email,
password, MPRN and cookies are redacted. For more detail, turn on debug logging:

```yaml
logger:
  default: info
  logs:
    custom_components.esb_smart_meter: debug
```

## Examples

**Template sensor for yesterday's usage**

```yaml
template:
  - sensor:
      - name: "ESB Yesterday"
        unit_of_measurement: "kWh"
        state: >
          {% set today = states('sensor.esb_electricity_usage_today') | float %}
          {% set last24 = states('sensor.esb_electricity_usage_last_24_hours') | float %}
          {{ (last24 - today) | round(2) }}
```

**Alert on high daily usage**

```yaml
automation:
  - alias: "High electricity usage"
    trigger:
      - platform: numeric_state
        entity_id: sensor.esb_electricity_usage_today
        above: 30  # kWh
    action:
      - service: notify.mobile_app
        data:
          title: "High electricity usage"
          message: "Today's usage: {{ states('sensor.esb_electricity_usage_today') }} kWh"
```

**Run things in the cheap hours**

```yaml
template:
  - binary_sensor:
      - name: "Cheap electricity"
        state: "{{ states('sensor.esb_electricity_tariff_band') in ['night', 'boost'] }}"
```

You can rename any sensor from its entity settings (⚙️); entity IDs stay stable.

## Upgrading

Upgrade notes for older versions are in [docs/upgrading.md](docs/upgrading.md). Release notes for
every version are on the [Releases page](https://github.com/antoine-voiry/home-assistant-esb-smart-meter-integration/releases).

## Contributing

Bug reports, fixes and ideas are welcome.

- **Issues**: check [existing issues](https://github.com/antoine-voiry/home-assistant-esb-smart-meter-integration/issues) first, and include versions, a diagnostics file and what you expected.
- **Pull requests**: branch from `develop`, add tests, update the docs if behaviour changes, and open the PR against `develop`. Changes are tested there before a release brings them to `master`.

```bash
git clone https://github.com/antoine-voiry/home-assistant-esb-smart-meter-integration.git
cd home-assistant-esb-smart-meter-integration
pip install -r requirements-test.txt
pytest tests/
```

## Credits and licence

Heavily inspired by [badger707's ESB automation](https://github.com/badger707/esb-smart-meter-reading-automation)
and originally forked from [RobinJ1995's integration](https://github.com/RobinJ1995/home-assistant-esb-smart-meter-integration).
Thanks to everyone who has reported issues and sent patches.

Licensed under the terms in [LICENSE](LICENSE). This is an unofficial integration, used at your own
risk. For official support see the [ESB Networks help centre](https://www.esbnetworks.ie/help-centre).
