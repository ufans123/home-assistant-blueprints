# Spotify: Play Playlist, Album, or Artist V2 (Mapped Speakers)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fufans123%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fspotify_player_speaker_selection.yaml)

> **Version:** 2.0 | **Release Date:** NA | [← Back to Main Blueprints Repository](README.md)

A flexible Spotify automation blueprint for Home Assistant driven by two `input_select` helpers—one for choosing your music (playlists, albums, artists, or tracks) and one for selecting your active speaker or speaker group. Dynamically route playback to any mapped speaker from dashboard dropdowns or quick-action buttons without creating separate automations for every room or playlist.

> **Compatibility Note:** This is a new version and is **not compatible with V1**, as the target speaker or speaker group is now chosen dynamically via an `input_select` helper rather than a fixed entity, changing the underlying logic.

## Prerequisites

Before setting up this blueprint, make sure you have the following ready:
- **Spotify-Capable Media Players:** One or more configured `media_player` entities (individual speakers or speaker groups) capable of playing Spotify URLs/URIs—such as the official [Spotify Integration](https://www.home-assistant.io/integrations/spotify/), Spotcast, Music Assistant, or compatible Cast/smart speakers.
- **Playlist `input_select` Helper:** A Dropdown (`input_select`) helper created in Home Assistant (**Settings** > **Devices & Services** > **Helpers**) pre-populated with your desired playlist, mood, album, or artist names (e.g., `Chill`, `Workout`).
- **Speaker `input_select` Helper:** A second Dropdown (`input_select`) helper pre-populated with friendly names for the speakers or speaker groups you want to map (e.g., `Select an option`, `Living Room`, `Kitchen`, `Downstairs`).

---

## Use Cases

- **Multi-Room Dashboard Jukebox:** Pair a music dropdown with a speaker selector dropdown (or quick-tap buttons using cards like `custom:bubble-card` or `custom:lcards-select-menu`) to launch and move Spotify playback between rooms on the fly.
- **Single-Automation Library & Speaker Management:** Manage dozens of playlists, albums, artists, and tracks—along with all your speakers and groups—inside a single automation. Adding new music or speakers only requires updating the helper and pasting the link or entity ID into the corresponding map.
- **Multiple Dropdown Lists:** If you want multiple music dropdowns (for example, one for Moods and one for Artists), create another instance of the automation and reuse the same **Speaker or Group Dropdown Helper**.
- **Build Your Dashboard Remotes:** Add media player cards alongside your dropdowns or buttons to create clean, unified remotes for phones or tablets.
- **Pair with Lighting Automations:** For mood and enjoyment while chilling, add lighting automations to your dashboard.

---

## Features

- **Dynamic Speaker & Group Mapping:** Maps a friendly-name `input_select` helper directly to single `media_player` entities or speaker groups via a key-value **Speaker / Group Map**. Changing the speaker automatically stops playback on the previous speaker and starts the selected music on the new target.
- **Dynamic Media Mapping:** Maps `input_select` options directly to Spotify URLs (`https://open.spotify.com/...`) or URIs (`spotify:...`) using a flexible key-value YAML object—automatically detecting whether the target is a `playlist`, `album`, `artist`, or `track`.
- **No Practical Limits:** Add as many playlists, albums, artists, tracks, or speakers as needed (limited only by Home Assistant's 255-character state length for individual option names).
- **Non-Intrusive Starting Volume:** Optional baseline volume setting applies *only* when the target speaker is currently `off`, `idle`, or `standby`. Switching playlists or speakers while the target is already active preserves your manual volume adjustments.
- **Graceful Unmapped Option Handling:** If either the music option or the speaker option does not have a matching entry in its map (such as a `"Select an option"` placeholder), the automation safely exits without errors.
- **Clean Stop & Switch Logic (`mode: restart`):** Automatically sends `media_player.media_stop` to the target player (and the previous player when switching speakers) with `continue_on_error: true` before starting the new stream.
- **Clean Categorized UI:** Organized into sections (`Entities & Target Selection`, `Spotify Media Mapping`, and `Optional Playback Settings`) with inline descriptions and starter examples.
- **Behavior Mapping:**

  | Event / Speaker State | Action Taken |
  | :--- | :--- |
  | **Music Option Selected (Valid Speaker Mapped)** | Stops current playback on the target speaker and starts the new Spotify selection. |
  | **Speaker Option Changed (Valid Music Mapped)** | Stops playback on both the previous speaker and the new target speaker, then starts the selected music on the new speaker. |
  | **Unmapped Option Selected (Music or Speaker)** | Safely aborts without triggering playback or errors. |
  | **Playback Started (Target `off` / `idle` / `standby`)** | Applies **Initial Starting Volume** (if greater than `0`) before starting playback. |
  | **Playback Started (Target `playing` / `paused`)** | Starts the new selection while preserving current target speaker volume. |

---

## Blueprint Inputs

| Input | Section | Description | Required? | Default |
| :--- | :--- | :--- | :--- | :--- |
| **Playlist Input Select Helper** | Entities & Target Selection | Dashboard dropdown helper (e.g., `Spotify Mood`) that triggers playback when its selected music option changes. | **Yes** | N/A |
| **Speaker or Group Dropdown Helper** | Entities & Target Selection | Dashboard dropdown helper (e.g., `Speaker Choice`) where you pick one speaker or group at a time. | **Yes** | N/A |
| **Speaker / Group Map** | Entities & Target Selection | Key-value pairs mapping each speaker dropdown option (left) to one `media_player` entity ID (right). Keys are case-sensitive. | **Yes** | Starter examples (`Living Room`, `Kitchen`, `Downstairs`) |
| **Media Map** | Spotify Media Mapping | Key-value pairs (`Option Name: Spotify Link`) linking each playlist `input_select` option to a Spotify URL or URI. Keys are case-sensitive. | **Yes** | Starter examples (`Chill`, `Workout`) |
| **Initial Starting Volume** | Optional Playback Settings | Optional baseline volume (`0` to `1` in `0.05` steps) applied only when starting playback from an `off`, `idle`, or `standby` state. Set to `0` to disable. | No | `0` |

---

## 💡 Important Notes & Pro-Tips

- **Exact Case-Sensitive Matching:** The keys on the left side of both **Speaker / Group Map** and **Media Map** must match the option names in your `input_select` helpers character-for-character (including capitalization and spaces).
- **Placeholder Option Trick:** Add an unmapped option like `Select an option` as the first entry in your speaker (and/or playlist) `input_select` helper. Because it isn't listed in the map, selecting it won't trigger playback—giving you a clean idle state for your dashboard dropdown.
- **Using Multiple Music Dropdowns:** If you create multiple automation instances to handle separate dropdown lists while sharing the same speaker helper, consider adding a small companion automation that resets the other playlist dropdowns back to `'Select an option'` whenever one changes, keeping your dashboard clean (I will be adding a companion blueprint that does this).
- **Dashboard Button Setup:** Prefer tap buttons over a dropdown? Use a `horizontal-stack` of standard Button cards, `custom:mushroom-chips-card`, or `custom:lcards-select-menu` calling the `input_select.select_option` action:
  ```yaml
  type: horizontal-stack
  cards:
    - type: button
      name: Chill
      icon: mdi:coffee
      tap_action:
        action: perform-action
        perform_action: input_select.select_option
        target:
          entity_id: input_select.spotify_mood
        data:
          option: Chill
    - type: button
      name: Workout
      icon: mdi:dumbbell
      tap_action:
        action: perform-action
        perform_action: input_select.select_option
        target:
          entity_id: input_select.spotify_mood
        data:
          option: Workout
- Active Spotify Connect Sessions: If playback ever routes to multiple speakers unexpectedly, check whether your target media player is part of an active speaker group or holding onto a prior Spotify Connect session.

## Installation

### Method 1: Click to Import (Easiest)
Click the badge below to import this blueprint directly into your Home Assistant instance:

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fufans123%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fspotify_player_speaker_selection.yaml)

### Method 2: Manual Installation
1. Download or clone the raw YAML file from this repository: [`spotify_player_speaker_selection.yaml`](https://github.com/ufans123/home-assistant-blueprints/blob/main/spotify_player_speaker_selection.yaml)
2. In your Home Assistant configuration directory, navigate to your blueprints folder (e.g., `config/blueprints/automation/ufans123/`).
3. Paste the code into a file named `spotify_player_speaker_selection.yaml`.
4. Reload your automations or restart Home Assistant.

### Method 3: Manual Installation using the Blueprints Dashboard (Easier)
1. Copy the following URL: `https://github.com/ufans123/home-assistant-blueprints/blob/main/spotify_player_speaker_selection.yaml`
2. Navigate to your Home Assistant Blueprints Dashboard UI (Settings > Automations & Scenes > Blueprints).
3. In the bottom right corner, click on the Import blueprint button.
4. Paste in the URL and follow the prompts.

---
## Related Links
| Blueprint | Description | 
| :--- | :--- | 
|[Spotify NFC Jukebox with Smart Tracker](https://github.com/ufans123/home-assistant-blueprints/blob/main/spotify-nfc-trigger.md)|Intelligent Spotify jukebox automation for NFC tags featuring smart state management (resumes, pauses, switches/restarts) and an offline/unavailable speaker safety reset.|
|[Spotify: Play Playlist, Album, or Artist V.1](https://github.com/ufans123/home-assistant-blueprints/blob/main/spotify-dashboard-player.md)|A clean, flexible Spotify automation blueprint for Home Assistant driven by an input_select helper. Link any number of playlists, albums, or artists to dropdown options using a simple key-value Media Map—allowing you to launch and switch music from dashboard dropdowns, quick-action buttons, without creating separate automations for every playlist.|
---

## Changelog

| Version | Date | Summary of Changes |
| :--- | :--- | :--- |
| **v2.0** | NA | Initial release - Replacement for V.1 now using additional Input Select Helper for mapping speaker selection. |
