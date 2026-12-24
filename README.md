# Incident World Clock

A shareable dashboard that shows the current time in several time zones, plus a counter for the time since an incident started. It is a single `index.html` with no dependencies and no build step.

## URL parameters

Everything you set in the UI is saved in the URL, so sharing the link shares the setup.

| Parameter  | Example                          | Meaning |
|------------|----------------------------------|---------|
| `tz`       | `Europe/Berlin,America/New_York` | Comma-separated [IANA time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). UTC is always shown. The tiles are sorted by UTC offset, whatever the order in the link. Without `tz`, your own time zone is added. |
| `theme`    | `dark` or `light`                | Without it, the system setting is used. |
| `incident` | `2026-12-24T09:30Z`              | Incident start. Read as UTC unless it has an offset. |

Example:

```
index.html?tz=America/New_York,Europe/Berlin,Asia/Kolkata&theme=dark&incident=2026-12-24T09:30Z
```

The times come from the clock of the device that opens the page.

## Publishing with GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`. The page is then available at <https://wahlflo.github.io/IncidentWorldClock/>.
