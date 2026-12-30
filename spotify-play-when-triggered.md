# Spotify Play Media on Triggers

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fufans123%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fspotify_play_when_triggered.yaml)
> **Version:** 1.0 | **Initial release:** 2026-12-30 | [← Back to Main Blueprints Repository](README.md)

A flexible Spotify automation blueprint for Home Assistant that plays any Spotify track, playlist, album, or artist on a target media player when one or more configured triggers fire. Automatically parses Spotify share links (stripping `?si=` tracking parameters and regional prefixes) and includes built-in protection against interrupting music that is already playing.

## Prerequisites

Before setting up this blueprint, make sure you have the following ready:
- **Spotify Integration:** The official [Spotify Integration](https://www.home-assistant.io/integrations/spotify/) (or a compatible player such as Spotcast or Music Assistant) must be configured in Home Assistant with your Spotify account linked and media player entities available.
- **Spotify Premium Account:** Required by the Spotify Web API to initiate playback on target devices.

---

## Use Cases

- **Seasonal & Ambient Lighting Scenes:** Automatically play a holiday song or ambient playlist when you turn on a smart plug, lamp, or holiday tree lights.
- **Morning & Evening Routines:** Combine multiple triggers (such as a scheduled morning alarm, motion sensor in the kitchen, or bedside button press) to kick off a daily playlist without restarting it every time someone walks past the sensor.
- **Arrival & Zone Welcome Audio:** Trigger your favorite welcome track or playlist when arriving home or entering a room, while leaving existing playback untouched if someone else is already listening to music.

---

## Features

- **Multi-Trigger Support:** Uses Home Assistant's native `trigger` selector so you can combine unlimited triggers—lights/switches turning on, motion sensors, scheduled times, button presses, or zone entries—inside a single automation.
- **Automatic Spotify Link & Type Parsing:** Paste standard web links directly from Spotify's **Share → Copy link** button. The blueprint automatically strips `?si=` query parameters, normalizes `/intl-.../` regional URL segments, and detects whether the link is a `track`, `playlist`, `album`, or `artist` (with fallback support for native `spotify:` URIs).
- **Active Playback Protection:** Includes an optional **Do Not Interrupt Active Playback** toggle (enabled by default) that checks whether the target speaker is already `'playing'` before starting new audio.
- **Behavior Mapping:**

  | Event / Speaker State | Action Taken |
  | :--- | :--- |
  | **Trigger Fires (Speaker Idle / Off / Paused)** | Cleans the Spotify URL, detects the media type, and starts playback on the target speaker. |
  | **Trigger Fires (Speaker Playing & Protection Enabled)** | Skips execution so active music is not interrupted or restarted. |
  | **Trigger Fires (Speaker Playing & Protection Disabled)** | Immediately switches playback to the configured Spotify URL. |

---

## Blueprint Inputs

| Input | Description | Required? | Default |
| :--- | :--- | :--- | :--- |
| **Triggers** | One or more Home Assistant triggers (e.g., switch/light turning on, motion detected, time of day, button press, or zone entry) that initiate playback. | **Yes** | N/A |
| **Media Player** | The target `media_player` entity or speaker where the Spotify audio will play. | **Yes** | N/A |
| **Spotify URL** | The Spotify web URL (or `spotify:` URI) of the track, playlist, album, or artist to play (browse via [open.spotify.com](https://open.spotify.com)). Tracking parameters like `?si=...` are stripped automatically. | **Yes** | `https://open.spotify.com/...` |
| **Do Not Interrupt Active Playback** | When enabled, prevents the automation from starting or restarting playback if the target media player is already in the `'playing'` state. | No | `true` |

---

## 💡 Important Notes & Pro-Tips

- **Active Output Source:** If you are using the official Spotify integration, ensure the target playback device has been awakened or selected as an active Spotify Connect source so the Spotify API can reach it.
- **Motion & Repeating Triggers:** Keep **Do Not Interrupt Active Playback** enabled (`true`) whenever using repeating triggers like motion or presence sensors so your playlist isn't restarted from track 1 every time movement is detected.

---

## Installation

### Method 1: Click to Import (Easiest)
Click the badge below to import this blueprint directly into your Home Assistant instance:

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fufans123%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fspotify_play_when_triggered.yaml)
### Method 2: Manual Installation
1. Download or clone the raw YAML file from this repository: [spotify_play_when_triggered.yaml](https://github.com/ufans123/home-assistant-blueprints/blob/main/spotify_play_when_triggered.yaml)
2. In your Home Assistant configuration directory, navigate to your blueprints folder (e.g., `config/blueprints/automation/ufans123/`).
3. Paste the code into a file named `spotify_play_when_triggered.yaml`.
4. Reload your automations or restart Home Assistant.

### Method 3: Manual Installation using the Blueprints Dashboard (Easier)
1. Copy the following URL: `https://github.com/ufans123/home-assistant-blueprints/blob/main/spotify_play_when_triggered.yaml`
2. Navigate to your Home Assistant Blueprints Dashboard UI (**Settings** > **Automations & Scenes** > **Blueprints**).
3. In the bottom right corner, click on the **Import blueprint** button.
4. Paste in the URL and follow the prompts.

---

## Changelog

| Version | Date | Summary of Changes |
| :--- | :--- | :--- |
| **v1.0** | 2026-12-30 | Initial release |
