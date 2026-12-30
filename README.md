# Denlight for Home Assistant

See what's playing on every [Denlight](https://denlight.yeix.io) player in Home Assistant, control them, and automate around what you watch.

- A media player for every Denlight player: the web player, the phone and tablet apps, and the TV apps. Play, pause, seek, stop, next episode, volume, and start any title from the media browser or an automation.
- Sleep timer and subtitle actions.
- Sensors for what's playing now, each library's size, and the newest addition, and a button that scans every library.
- An **Activity** event entity and `matinee_event` bus events for playback, new titles and finished scans.
- Set up without API keys: Home Assistant finds Denlight on your network, shows a code, and you approve it in Denlight, like signing in a TV.

The [Home Assistant page of the Denlight guide](https://denlight.yeix.io/docs/server/home-assistant/) has everything: setup, actions, events and example automations.

## Install

1. In HACS, choose **Custom repositories** in the menu and add `https://github.com/yeixio/matinee-home-assistant` as an **Integration**.
2. Search HACS for **Denlight**, download it, and restart Home Assistant.
3. Denlight shows up under **Settings → Devices & services → Discovered**. Click **Add**, then approve the code on your server's `/link` page while signed in as an admin.

Needs Home Assistant 2026.1 or newer and a Denlight server with remote control (v0.1.1 or newer).

## Development

```sh
python -m venv .venv && .venv/bin/pip install -r requirements-test.txt
.venv/bin/pytest
```

The tests run Home Assistant against a pretend Denlight server (`tests/conftest.py`). The server's API is documented in `internal/api/openapi.yaml` in [yeixio/denlight](https://github.com/yeixio/denlight), and how players take commands in its `docs/remote-control.md`.

## Support Denlight

Denlight for Home Assistant is free and open source. If it's useful to you, you can [donate to Denlight](https://yeix.io/denlight/donate), once or monthly, by card. Donations pay for its development. Nothing is held back for donors.

[![Donate to Denlight](https://img.shields.io/badge/Donate-Support_Denlight-ff6a55?style=for-the-badge&logo=stripe&logoColor=white)](https://yeix.io/denlight/donate)

## License

Apache License 2.0, the same as Home Assistant, so the integration can move into Home Assistant itself one day.
