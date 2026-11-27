# Tavern Pocket Phone v0.2

Compact draggable phone-shaped overlay for SillyTavern, intended for mobile screens.

## Apps
- Home screen with icons
- Weather by city (Open-Meteo, no API key)
- Contacts, notes, to-do list
- Stopwatch timer
- Roleplay time settings: auto-detect an explicit HH:MM in the latest 15 chat messages, or set a manual time

## Privacy
Contacts, tasks, notes, timer, time mode, and position are stored in browser localStorage. Weather queries send the typed city to Open-Meteo. Automatic roleplay-time detection reads recent chat text in the page locally and does not transmit it.

## Install
Install from SillyTavern Extensions > Install from URL using this repository, or copy this folder into `data/default-user/extensions/TavernPocketPhone` (replace `default-user` with your user directory), then refresh SillyTavern.
