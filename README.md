# AutoRepBar (WotLK 3.3.5a)

A lightweight, zero-config addon for World of Warcraft: Wrath of the Lich King (3.3.5a / Interface `30300`) that automatically switches your watched reputation bar whenever you gain reputation with a faction.

## Features
- **Automatic Switching:** Listens for `CHAT_MSG_COMBAT_FACTION_CHANGE` and immediately updates your watched reputation bar to the faction you just gained standing with.
- **Locale-Safe Pattern Matching:** Dynamically builds its matching pattern from the client's `FACTION_STANDING_INCREASED` global string, so it works across localized 3.3.5a clients.
- **Collapsed Header Support:** Automatically expands collapsed faction headers in your Reputation tab so child factions can be found and tracked.
- **Lightweight:** Zero saved variables, zero configuration UI, and minimal memory/CPU footprint.

## Requirements
- **World of Warcraft:** 3.3.5a (Interface: `30300`)

## Installation
1. Download or clone this repository:
   ```bash
   git clone https://github.com/missdyrella/wotlk-335a-auto-rep-bar.git
   ```
2. Copy the `AutoRepBar` folder into your WoW AddOns directory:
   ```text
   <WoW Folder>\Interface\AddOns\AutoRepBar\
   ```
3. Ensure **AutoRepBar** is enabled on the character select screen.
4. Gain reputation with any faction in-game—your watched reputation bar will switch automatically.

## Notes
- When gaining reputation with multiple factions simultaneously (such as capital city spillover rep), the last faction message received will be the one displayed on your watched bar.
- Expanding a collapsed faction header to locate a child faction leaves that header expanded in your Reputation tab.

## Links
- **Repository:** https://github.com/missdyrella/wotlk-335a-auto-rep-bar
- **Author:** Dyrella