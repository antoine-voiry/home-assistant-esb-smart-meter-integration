# Upgrading

Back to the [README](../README.md).

## Upgrading from 1.3.x

Sensor display names are now translated and shown under the device name: for example
**ESB Electricity Usage: Today** becomes **ESB Smart Meter (XXXXXXXXXXX) Usage today**.
**Entity IDs do not change**, so automations and templates keep working. Names you set
yourself in the UI are kept.

The Last Update, API Status, Data Age and Circuit Breaker Status sensors move to the
device's **Diagnostic** section.

The **Usage history** and **Export history** sensors are replaced by the statistics above.
On the first start after upgrading, the integration copies all their history (including
anything older than ESB's ~2-year window) into the new statistics, switches your Energy
dashboard to them, and removes the two old sensors. The old statistics are left in place:
once you're happy, delete them from **Developer tools** → **Statistics**.

That first start also backfills everything ESB provides (about 2 years), in the background
so setup isn't held up. After that, each refresh imports only the last 7 days — or more
after an outage, or when ESB fills in older hours that were missing.

## Upgrading to 1.3.8

The period sensors (Today, Last 7 Days, This Month, …) no longer have a `state_class`.
They were producing negative long-term statistics because their windows move.
Use the statistics described in [Energy Dashboard Integration](../README.md#use-it-in-the-energy-dashboard).

After upgrading, Home Assistant lists the old period statistics under
**Developer tools → Statistics** as "no longer has a state class". Click **Fix issue → Delete**
for each one. Your imported history is not affected.
