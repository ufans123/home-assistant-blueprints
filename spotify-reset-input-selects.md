# Spotify Companion: Reset Other Input Selects
**Companion for Spotify: Play Playlist, Album, or Artist V2 (Mapped Speakers)**

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fufans123%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fspotify_reset_input_selects.yaml)

> **Version:** 1.0 | **Release Date:** TBD | [← Back to Main Blueprints Repository](README.md)

A lightweight companion blueprint for Home Assistant that keeps multiple Spotify `input_select` dropdown helpers mutually exclusive. Whenever you select an active option in one monitored dropdown, every other dropdown sharing your reset label automatically resets back to your placeholder option—keeping your dashboard clean without duplicating peer lists inside every playback automation.

> **Companion Note:** Designed to pair cleanly with [Spotify: Play Playlist, Album, or Artist V2 (Mapped Speakers)](https://github.com/ufans123/home-assistant-blueprints/blob/main/spotify-player-speaker-selection.md). Only **one instance** of this companion automation is needed for your entire group of Spotify dropdowns.

## Prerequisites

Before setting up this blueprint, make sure you have the following ready:
- **Spotify `input_select` Helpers:** Two or more Dropdown (`input_select`) helpers created in Home Assistant (**Settings** > **Devices & Services** > **Helpers**), each containing the exact same placeholder option (e.g., `Select an option`).
- **Home Assistant Label:** A label created in **Settings** > **Labels** (default: `Spotify Select`) assigned to every `input_select` helper that should be reset as part of the group.

---

## Use Cases

- **Clean Multi-Dropdown Dashboards:** Use separate dropdowns for Moods, Radio, Top Mixes, or Artists and automatically clear the inactive ones the moment you pick a new option from another list.
- **Simple One-Place Maintenance:** Avoid editing every playback automation whenever you add a new dropdown—just tag the new helper with your reset label and add it to the monitored list in this single companion automation.
- **One-Way Resets:** Exclude a helper from the **Monitored Spotify Input Selects** list while keeping the reset label assigned if you want it to be cleared *by* the group without clearing the others when it changes.

---

## Features

- **Label-Based Reset Targeting:** Uses Home Assistant's native `label_entities()` function to automatically reset every helper sharing the configured label—except the one that just changed.
- **Loop-Safe Reset Logic:** Ignores state changes *to* your placeholder option (e.g., `Select an option`), preventing infinite reset loops.
- **Clean Categorized UI:** Organized into two sections (`1. Helpers That Trigger a Reset` and `2. Reset Label & Placeholder Option`) with clear inline descriptions and sensible defaults.
- **Behavior Mapping:**

  | Event | Action Taken |
  | :--- | :--- |
  | **Monitored Helper Changed to Active Option** | Resets all other helpers sharing **Reset Label Name** back to **Default / Idle Option**. |
  | **Monitored Helper Changed to Placeholder Option** | Safely ignored—no other helpers are reset. |
  | **Labeled Helper Not in Monitored List Changes** | Does not trigger a reset, but will still be reset when any monitored helper changes. |

---

## Blueprint Inputs

| Input | Section | Description | Required? | Default |
| :--- | :--- | :--- | :--- | :--- |
| **Monitored Spotify Input Selects** | 1. Helpers That Trigger a Reset | Select all Spotify `input_select` helpers that should reset the rest of the group when changed. | **Yes** | N/A |
| **Reset Label Name** | 2. Reset Label & Placeholder Option | Exact name of the Home Assistant label (**Settings** > **Labels**) assigned to all helpers in this reset group. | **Yes** | `Spotify Select` |
| **Default / Idle Option** | 2. Reset Label & Placeholder Option | Exact, case-sensitive text of the placeholder option inside each helper representing "nothing selected." | **Yes** | `Select an option` |

---

## 💡 Important Notes & Pro-Tips

- **Exact Case-Sensitive Matching:** Both **Reset Label Name** and **Default / Idle Option** must match your Home Assistant label name and helper option text character-for-character (including capitalization and spaces).
- **Safe with Playback Automations:** Make sure your playback automations treat the placeholder option (e.g., `Select an option`) as an unmapped/idle state so resetting inactive dropdowns never interrupts playback. (Both V1 and V2 Spotify blueprints handle this automatically.)
- **Adding a New Dropdown Later:** Create the new `input_select` helper with the same placeholder option, assign your reset label to it, and add it to **Monitored Spotify Input Selects** in this automation.

## Installation

### Method 1: Click to Import (Easiest)
Click the badge below to import this blueprint directly into your Home Assistant instance:

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fufans123%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fspotify_reset_input_selects.yaml)

### Method 2: Import via Blueprints Dashboard URL
1. Copy the following URL: `https://github.com/ufans123/home-assistant-blueprints/blob/main/spotify_reset_input_selects.yaml`
2. Navigate to your Home Assistant Blueprints Dashboard UI (**Settings** > **Automations & Scenes** > **Blueprints**).
3. In the bottom right corner, click the **Import blueprint** button.
4. Paste in the URL and follow the prompts.

### Method 3: Manual Installation
1. Download or clone the raw YAML file from this repository: [`spotify_reset_input_selects.yaml`](https://github.com/ufans123/home-assistant-blueprints/blob/main/spotify_reset_input_selects.yaml)
2. In your Home Assistant configuration directory, navigate to your blueprints folder (e.g., `config/blueprints/automation/ufans123/`).
3. Paste the code into a file named `spotify_reset_input_selects.yaml`.
4. Reload your automations or restart Home Assistant.

---

## Related Links

| Blueprint | Description |
| :--- | :--- |
| [Spotify: Play Playlist, Album, or Artist V2 (Mapped Speakers)](https://github.com/ufans123/home-assistant-blueprints/blob/main/spotify-player-speaker-selection.md) | Play Spotify playlists, albums, or artists driven by two `input_select` helpers—one for music selection and one for mapped speaker or speaker group selection. |
| [Spotify: Play Playlist, Album, or Artist V.1](https://github.com/ufans123/home-assistant-blueprints/blob/main/spotify-dashboard-player.md) | A clean, flexible Spotify automation blueprint for Home Assistant driven by an `input_select` helper. Link any number of playlists, albums, or artists to dropdown options using a simple key-value Media Map. |

---

## Changelog

| Version | Date | Summary of Changes |
| :--- | :--- | :--- |
| **v1.0** | TBD | Initial release – Decoupled companion blueprint for resetting mutually exclusive Spotify `input_select` helpers using Home Assistant labels. |
