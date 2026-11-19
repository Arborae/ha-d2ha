# ha-d2ha – Agent Guide

The Home Assistant integration for D2HA, in the catalogue of Home Assistant's Marketplace
(the HACS default list).
**Claude** owns this repository and the app repository (`Arborae/docker2homeassistant`).
Kimi is no longer used: its area passed to Claude on 2026-11-19. **Antigravity** (Google) is
the supporting assistant, for reviews and second opinions. The owner merges and releases.

## Layout

- `custom_components/d2ha/` – the integration:
  - `api.py` – the async client. **Use only what
    [API.md](https://github.com/Arborae/docker2homeassistant/blob/main/API.md) describes.**
    If something is missing, open an issue labelled `claude` in the app repository.
  - `config_flow.py` – URL + bearer token, re-authentication.
  - `coordinator.py` – polls `/info`, `/containers?ha=1` and `/jobs`; faster while jobs run.
  - `update.py`, `sensor.py`, `button.py`, `entity.py`, `const.py`.
  - `strings.json`, `translations/{en,it}.json` – every user-visible string, both languages.
- `tests/` – pytest with pytest-homeassistant-custom-component; the fake D2HA server in
  `tests/conftest.py` follows API.md.
- `.github/workflows/` – pytest, hassfest, HACS validation, repository checks.

## Rules (same as the main repository)

- Tasks are GitHub issues in `Arborae/docker2homeassistant` labelled `claude` (older issues
  labelled `kimi` are Claude's too); one branch per
  issue, from an up-to-date `main`, named `<type>/<issue>-<short-name>`; the pull request
  says `Closes Arborae/docker2homeassistant#<issue>`.
- Before a pull request: facts from the source, tests pass (`pytest -q`), new behaviour has
  tests, Unix line endings, no permission changes, no secrets or personal data, read your
  whole diff.
- Every pull request gets a second review before the owner merges it: by the supporting
  assistant (Antigravity) when available, otherwise by the owner.
- Commits use the GitHub noreply address and a `Co-Authored-By` trailer with the agent name.
- Entities are built on the container `key`, never on `id` or `name`. Never log or expose
  the token.
