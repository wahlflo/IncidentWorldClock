# World Clock for incidents

One page that shows every team the current time in all the time zones that matter, and how long the incident has been running. Set it up once, share the link, and everyone sees the same view.

**Open it here: <https://wahlflo.github.io/IncidentWorldClock/>**

Or start with a [ready-made example](https://wahlflo.github.io/IncidentWorldClock/?tz=America/New_York,Europe/Berlin,Asia/Kolkata&incident=2026-12-24T09:30Z).

## Quick start

1. Open the page. You see UTC and your own time zone.
2. Click **+ Add time zone** (bottom right) and pick the zones you need. You can search by city, zone, abbreviation or offset, for example `Mumbai`, `CET` or `+05:30`.
3. Click the counter (top right) to set when the incident started.
4. Click **Copy link** (bottom left) and send the link to everyone.

To remove a time zone, move the mouse over its tile and click **×**. The button at the top left switches between dark and light mode.

## What a tile shows

- The name and abbreviation of the time zone, such as *Central European Standard Time* and *- CET -*
- The date and the time
- The offset to UTC, with `+1 day` or `−1 day` if the date there differs from the UTC date
- The city, at the bottom left

UTC is always shown. Tiles are sorted by their offset to UTC, and daylight saving time is applied automatically. When space is tight, tiles get smaller and leave out details such as the seconds, the full name or the date.

Some abbreviations have more than one meaning: `IST` can be India, Israel or Ireland. If in doubt, go by the offset.

## Incident start

The counter at the top right shows how many days, hours and minutes have passed since the incident started. Click it to choose one of these:

- **Count from now** starts the counter at this moment.
- **Set start time** uses a date and time you enter. **Enter it in UTC, not in your local time.** The text below the field shows how long ago that was, so you can check it. Times in the future are not accepted.
- **Clear counter** removes the start time.

The link stores the start time, not the elapsed time. Anyone who opens it later sees the correct, current duration.

## Sharing

All settings are part of the link. A link you have already sent does not change: if you add a time zone or correct the start time, send the new link.

## Building a link yourself

Start with the address, add `?`, then add the parameters you need, separated by `&`:

```
https://wahlflo.github.io/IncidentWorldClock/?tz=Europe/Berlin,Asia/Tokyo&theme=dark&incident=2026-12-24T09:30Z
```

All parameters are optional and can be in any order.

| Parameter | What it does | Without it |
|---|---|---|
| `tz` | Time zones to show, separated by commas | Your own time zone is shown |
| `theme` | `dark` or `light` | Your system setting is used |
| `incident` | Start time of the incident | The counter is not running |

### `tz`: time zones

Use names in the form `Region/City`, with `_` instead of spaces, such as `America/New_York`. Abbreviations such as `CET` are not recommended, because a city always gives the right time in summer and winter. You do not need to add UTC.

| Place | Name |
|---|---|
| San Francisco, Seattle | `America/Los_Angeles` |
| Chicago, Dallas | `America/Chicago` |
| New York, Boston | `America/New_York` |
| São Paulo | `America/Sao_Paulo` |
| London | `Europe/London` |
| Berlin, Munich | `Europe/Berlin` |
| Dubai | `Asia/Dubai` |
| Mumbai, Bangalore | `Asia/Kolkata` |
| Singapore | `Asia/Singapore` |
| Tokyo | `Asia/Tokyo` |
| Sydney | `Australia/Sydney` |

For other places, add the city on the page and copy the name from the link, or look it up in the [full list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) (column *TZ identifier*).

### `incident`: start time

Write it as `YYYY-MM-DDThh:mmZ`, in 24-hour format. The `T` separates date and time, and the `Z` means UTC.

| You write | Meaning |
|---|---|
| `2026-12-24T09:30Z` | 24 December 2026, 09:30 UTC |
| `2026-12-24T09:30` | The same: without a zone, the time is read as UTC |
| `2026-12-24T10:30+01:00` | The same moment, written as local time in Berlin in winter |

If the time is in the future, the page counts down to it.

### Examples

- Three time zones: <https://wahlflo.github.io/IncidentWorldClock/?tz=America/Los_Angeles,Europe/London,Asia/Singapore>
- Running incident in dark mode: <https://wahlflo.github.io/IncidentWorldClock/?tz=America/New_York,Europe/Berlin&theme=dark&incident=2026-12-24T09:30Z>
- Start time given in local time: <https://wahlflo.github.io/IncidentWorldClock/?tz=Europe/Berlin&incident=2026-12-24T10:30+01:00>

## If something looks wrong

- **"Ignored from the link: …"** A part of the link was not understood, usually a typing error in a time zone or the start time. Everything else still works.
- **The counter is off by one or more hours.** The start time was probably entered in local time instead of UTC.
- **All times are slightly off.** The page uses the clock of your device. Check that it is set correctly.
