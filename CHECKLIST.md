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
- [ ] 21.12. Alerts part and watch switch in the weather program · Place view part, watch switch per place, attribution always visible
- [ ] 21.12. Alerts view · Later, after the alert module exists (WX-8)
- [ ] 21.12. Release caller once WX-4 has content
- [ ] 21.12. Show source credit with licence link on every forecast view · MET Norway terms; never use the name or logo "Yr"
- [ ] 21.12. Time-bar component · Use the existing one; if none fits, open a card at the components repo, never draw here
- [ ] 21.12. Weather cut row about notifications is wrong · The weather cut says notifications do not exist, but the notification system exists; correct the row and the reminder planning
- [ ] 21.12. Weather forecast slice needs places · Forecast for one entered point, read-only with attribution, through an own adapter; the licence of the WMO tables is open; needs a place service or a point-only first slice
- [ ] 21.12. Weather repositories already exist · The weather program and weather module repositories already exist on the organisation; the cut calls them new; check and decide reuse (decision needed)
- [ ] 21.12. Weather source adapter for the MET Norway service · New repository fs-weather-source-metno (proposed) as a thin adapter with recorded answers, own quantity names as data, honouring the service terms; starts after rename round R-2
- [ ] 21.12. Weather waits for interface 0.7.x · The weather trait is planned after the 0.7.0 tag; skeleton only
- [ ] 21.12. Weather: family word for source adapters · Whether source adapters are named fs-weather-source with the provider, or fs-lib with the provider (decision needed)
- [ ] 21.12. Weather: no usable Rust client for MET Norway · The only Rust client for the MET data is a stale MIT crate from 2023; the choice is to pin it behind an adapter or write our own client (decision needed)
- [ ] 21.12. WX-4: program 0.1.0 as data only · Forms for places, forecast view and time bars; settings for sources, units, coarsening (may only get coarser) and cache time; sample data with no network; waits for WX-3
- [ ] 21.12. Weather module idea · A module fetches current weather for all programs (calendar, tasks, dashboard); location as its own shared module (GeoJSON, geo URI, platform location APIs); sources to check first (open weather data providers, Met Norway, DWD); providers swappable; location only on user request, never given to others
- [ ] 21.12. Weather use 1: planning warnings for outdoor tasks · Outdoor tasks and events carry a weather condition (frost, rain, wind, temperature); planning shows hints and warns in advance with an adjustable lead time; condition in the planning data, evaluation in the weather module, message through the notification module
- [ ] 21.12. Weather use 2: extreme warnings · Extreme warnings (storm, heat, heavy rain, frost) for the location, independent of planning, to all subscribed programs and users; check the OASIS CAP standard and the national warning feeds
- [ ] 21.12. Weather program with cross-program use · fs-weather gives a forecast; people store liked and disliked weather; the calendar shows weather; tasks can depend on it (frost stops building, with warnings); maps routes warn when too cold; suggestions (break, appointment on sunny weather, swimming); needs a position; design requested, queued behind the 0.7.0 gates.
- [ ] 21.12. Weather-dependent work (idea, not to build now) · a work classified in the UN CPC collection gets a default weather condition (ConditionSpec as data on the CPC entry); a task or event inherits it and may untick it; when the forecast does not fit inside a lead time, a workflow `reschedule` (variants `suggest` = default, `auto` = own items only) proposes a new date; shared dates are never moved automatically; the weather source is asked with a coarsened place only. Owner: planning, after weather phase 1 and the CPC collection
