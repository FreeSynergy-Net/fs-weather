# Checklist: fs-weather

Idea: weather = a program description (zero code: Forms + manifest + texts + icon names + sample data) over fs-module-weather.

These are the open items for this repo.

- [ ] Show the source credit with a link to its licence on every forecast view, and never use the name or logo "Yr" (MET Norway terms).
- [ ] WX-4: program 0.1.0 as data only: forms (places list with "add a place", forecast view for today and the next days, time bars of temperature and precipitation), settings (sources list, unit display, coarsening that may only get coarser, cache time), manifest, texts, icon names (freedesktop `weather-*`), sample data (3 places + one fixed recorded forecast, no network). Waits for WX-3 (fs-module-weather).
- [ ] The source's attribution (licence) is visible on every forecast view.
- [ ] Time-bar / chart component: use the existing one; if none fits, open a card at the components repo, never draw in this repo.
- [ ] Alerts view: later, after the alert module exists (WX-8).
- [ ] Release caller (package build) once WX-4 has content.

Prepared with the help of an AI assistant (Claude).
