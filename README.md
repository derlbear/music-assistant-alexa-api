# Music Assistant Alexa API add-on

[![Test add-on CI](https://github.com/derlbear/music-assistant-alexa-api/actions/workflows/fork-test-addon.yml/badge.svg?branch=test-per-device-ma-user)](https://github.com/derlbear/music-assistant-alexa-api/actions/workflows/fork-test-addon.yml)
[![Documentation](https://img.shields.io/badge/docs-GitHub%20Pages-blue)](https://timlaing.github.io/music-assistant-alexa-api/)
[![License](https://img.shields.io/github/license/timlaing/music-assistant-alexa-api)](LICENSE)

> The install badge below links to the original upstream add-on, not this experimental test branch. Use the test repository URL in the instructions below for the fork.

Turn Amazon Echo devices into Music Assistant players. This repository packages the [Music Assistant Alexa skill service](https://github.com/timlaing/music-assistant-alexa-skill) as a Home Assistant Supervisor add-on for **aarch64** and **amd64**.

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https://github.com/timlaing/music-assistant-alexa-api)

## Experimental fork: per-device users and audiobooks

This branch packages the tested fork of the [Alexa skill service](https://github.com/derlbear/music-assistant-alexa-skill/tree/feature/per-device-ma-user). The upstream contribution is tracked in [PR #176](https://github.com/timlaing/music-assistant-alexa-skill/pull/176).

The test add-on is currently pinned to `2026.12.29-test.12`. It supports:

- Separate Music Assistant players and users for each Echo, including user-scoped catalogue searches and playback.
- Audiobook search by title, series and episode number; German responses and a two-turn audiobook dialogue.
- Schema-aware audiobook restart, chapter navigation and resume (chapterless books on older servers may need an updated server).
- German free music dialogue with a spoken title, artist, album, genre, playlist or favorites. Genres are resolved to matching catalogue playlists.
- Concurrent playback on separately mapped devices, subject to the connected provider's account and streaming limits.

### Install or update this test add-on

1. Add `https://github.com/derlbear/music-assistant-alexa-api#test-per-device-ma-user` to the Home Assistant add-on store.
2. Install **Music Assistant Alexa API (Test)**. Do not run the original and the test add-on on conflicting host ports.
3. In the add-on's Setup page, configure the public HTTPS skill and audio URLs, Amazon credentials, and Music Assistant Control API. Keep the existing personal skill when updating.
4. Configure Music Assistant's Alexa Devices provider with the test add-on's published LAN API port (default `5001`) and matching API credentials.
5. Redeploy the German interaction model and map each Echo to its own Music Assistant player and optional user in the Devices page. Configure music-provider access for those users in Music Assistant.

### Use the German audiobook dialogue

- Direct: `Alexa, sage Music Assistant, spiele das Hörspiel Bibi und Tina Folge 23.`
- Dialogue: `Alexa, sage Music Assistant, spiele das Hörspiel.` Then answer the question with a title or series and episode.

For a shorter phrase, create an Alexa routine triggered by `Hörspiel Kiste`, with the custom action `Sage Music Assistant, spiele das Hörspiel`. Select the requesting Echo as the execution device where supported. The internal skill invocation name stays `music assistant`.

See the [skill documentation](https://github.com/derlbear/music-assistant-alexa-skill/tree/feature/per-device-ma-user#german-audiobook-dialogue). German voice playback has been tested on real Echo devices; initial playback may take longer than subsequent requests. Independent provider history attribution and rapid pause/resume are still being validated.

### Use the German music dialogue

Say `Alexa, sage Music Assistant, wähle Musik`, then answer `Was möchtest du hören?` with your selection. For a shorter command, create an Alexa routine triggered by `Musik bitte` with the custom action `Sage Music Assistant, wähle Musik`. The audiobook routine can also use `Hörspiel bitte` as its trigger; keep its custom action unchanged. Both routines should execute on the Echo you spoke to. The music dialogue requires the German interaction model introduced in test.9; the dialogue has been tested on physical Echos. Upgrades from test.9 through test.12 do not require redeploying that model.

## Upstream quick start

1. Add the original repository to the Home Assistant add-on store (upstream badge above) and install **Music Assistant Alexa API add-on**.
2. Start the add-on and open **Web UI → Setup** through Home Assistant ingress.
3. Save the public audio URL and API credentials, connect Amazon and deploy your personal Alexa skill - see [Skill setup](https://timlaing.github.io/music-assistant-alexa-api/setup.html).
4. In Music Assistant's Alexa player provider, set **API URL** to `http://<HA-LAN-IP>:5000` (without `/ma`) and use the add-on API credentials for Basic Auth.

Alexa needs public HTTPS endpoints for the skill and the audio streams. Home Assistant Cloud (Nabu Casa) cannot provide them - see [Networking](https://timlaing.github.io/music-assistant-alexa-api/networking.html).

## Documentation

Full documentation: **https://timlaing.github.io/music-assistant-alexa-api/**

- [Installation](https://timlaing.github.io/music-assistant-alexa-api/installation.html)
- [Skill setup](https://timlaing.github.io/music-assistant-alexa-api/setup.html)
- [Configuration](https://timlaing.github.io/music-assistant-alexa-api/configuration.html)
- [Networking and reverse proxy](https://timlaing.github.io/music-assistant-alexa-api/networking.html)
- [Voice controls and Echo Show](https://timlaing.github.io/music-assistant-alexa-api/voice-controls.html)
- [Troubleshooting](https://timlaing.github.io/music-assistant-alexa-api/troubleshooting.html)

The add-on's own **Documentation** tab shows the quick reference in [DOCS.md](music-assistant-alexa-api/DOCS.md).

## Support

- Issues and requests: [timlaing/music-assistant-alexa-api](https://github.com/timlaing/music-assistant-alexa-api/issues)
- Release history: [Releases](https://github.com/timlaing/music-assistant-alexa-api/releases)

Many thanks to [@alams154](https://github.com/alams154) for the original API that this add-on packages.
