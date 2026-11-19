# D2HA for Home Assistant

<p align="center">
  <a href="https://github.com/Arborae/ha-d2ha/actions/workflows/tests.yml"><img src="https://github.com/Arborae/ha-d2ha/actions/workflows/tests.yml/badge.svg" alt="Tests" /></a>
  <a href="https://github.com/Arborae/ha-d2ha/actions/workflows/hassfest.yml"><img src="https://github.com/Arborae/ha-d2ha/actions/workflows/hassfest.yml/badge.svg" alt="Hassfest" /></a>
  <a href="https://github.com/Arborae/ha-d2ha/actions/workflows/hacs.yml"><img src="https://github.com/Arborae/ha-d2ha/actions/workflows/hacs.yml/badge.svg" alt="HACS" /></a>
  <a href="https://github.com/Arborae/ha-d2ha/releases/latest"><img src="https://img.shields.io/github/v/release/Arborae/ha-d2ha?color=00b585" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Home%20Assistant-2026.8%2B-18BCF2?logo=homeassistant&amp;logoColor=white" alt="Home Assistant 2026.8+" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Arborae/ha-d2ha" alt="License" /></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Arborae/ha-d2ha/main/images/social-preview.png" width="800" alt="D2HA for Home Assistant — container updates as native update entities" />
</p>

The Home Assistant integration for [D2HA](https://github.com/Arborae/docker2homeassistant):
know which containers have updates, read the release notes and update them — from your
dashboards and automations.

![The D2HA dashboard builds itself: counters, pending updates, containers grouped by stack and the maintenance actions](https://raw.githubusercontent.com/Arborae/ha-d2ha/main/images/dashboard.png)

## What you get

One device for every container you choose in D2HA (named after the container,
under the **D2HA** server device), each with:

- an **update entity** — installed and latest version, release notes of the exact new
  version, breaking changes flag, live progress while updating, *Install* to run the safe
  update (only when D2HA allows it); when a check fails, the `check_error` attribute says
  why;
- a **state sensor** — running, exited, health, image, stack, when it was created.

Plus server-wide entities:

- sensors: **updates available**, **containers running**, **unused images**, **last
  check** (when D2HA last looked for updates, and when it will look again);
- buttons: **Check for updates**, **Update all**, **Clean images** (the last two are hidden
  when D2HA runs in read-only mode).

Updates started from the D2HA web interface show their progress here too, and an
"updates available" sensor makes Telegram or mobile notifications a two-line automation.

![Settings → Updates: one row per container, with the image it runs](https://raw.githubusercontent.com/Arborae/ha-d2ha/main/images/settings-updates.png)

![The release notes of the exact new version, before you update](https://raw.githubusercontent.com/Arborae/ha-d2ha/main/images/update-release-notes.png)

## Dashboard

The integration ships a dashboard strategy: **Settings → Dashboards → Add dashboard →
D2HA** creates a page that builds itself — the counters, the pending updates with
release notes and install actions, the containers grouped by stack with health and
update status, and the maintenance actions. It is rebuilt from the live entities every
time it opens, with built-in cards only, in English and Italian, and needs nothing else
installed. With more than one D2HA server configured, the dashboard has one view each.
More in [the dashboard guide](https://arborae.github.io/docker2homeassistant/guide/dashboard/).

## Installation

Requires Home Assistant 2026.8 or later.

[![Open this repository in the Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=arborae&repository=ha-d2ha&category=integration)

1. Install the integration. The link above opens it in the Marketplace (or in HACS).
   - **Home Assistant 2026.11 or later:** open **Settings → Marketplace**, search for
     **D2HA**, then **Install** and **Restart Home Assistant**.
   - **Home Assistant 2026.8 to 2026.10:** open HACS, search for **D2HA**, download it
     and restart Home Assistant.
   - **If the search does not find it,** add `https://github.com/arborae/ha-d2ha` yourself
     with type **Integration**: **Add from link** in the Marketplace (the first time, it
     asks you to connect GitHub), or as a custom repository in HACS.
2. In D2HA, open **Settings → Home Assistant** and create an API token (shown once).
3. In Home Assistant, **Settings → Devices & services → Add integration → D2HA**: enter the
   address of D2HA (for example `http://127.0.0.1:12021` when they share a host) and the
   token.

Choose which containers appear in Home Assistant in D2HA, **Settings → Home Assistant**.
The full guide: [D2HA in Home
Assistant](https://arborae.github.io/docker2homeassistant/guide/home-assistant/).

## Notes

- The integration polls D2HA every 60 seconds (every 5 seconds while an update job runs)
  through the `/api/v1` API with the bearer token; the contract is
  [API.md](https://github.com/Arborae/docker2homeassistant/blob/main/API.md).
- Everything stays on your network: the integration only talks to your D2HA.
- Every container is its own device, named after the container. Devices have no area
  on their own: assign one (the device page, pencil icon) and Settings → Updates
  groups the rows by it.
- When a container is deleted, or you stop showing it to Home Assistant, its device and
  entities are removed after D2HA has not listed it for 24 hours. Nothing is removed
  while D2HA does not answer or lists no containers. To remove a device sooner, delete
  it from its page.

## Development

```bash
python3.14 -m venv .venv && .venv/bin/pip install -r requirements_test.txt
.venv/bin/pytest -q
```

The rules for contributions and for the AI assistants working on this repository are in
[AGENTS.md](AGENTS.md).

## License

GNU GPL v3.0, see [LICENSE](LICENSE). A project by [Arborae](https://github.com/Arborae).
