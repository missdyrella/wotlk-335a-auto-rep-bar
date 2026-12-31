AutoRepBar (WotLK 3.3.5a)
Author: Dyrella
Version: 1.0
Repository: https://github.com/missdyrella/wotlk-335a-auto-rep-bar

Description
-----------
A lightweight addon for World of Warcraft: Wrath of the Lich King (3.3.5a /
Interface 30300) that automatically switches your watched reputation bar
whenever you gain reputation with a faction.

Features
--------
  - Listens for CHAT_MSG_COMBAT_FACTION_CHANGE and updates your watched
    reputation bar automatically
  - Dynamically builds its match pattern from FACTION_STANDING_INCREASED
    for locale compatibility
  - Automatically expands collapsed faction headers to locate child factions
  - Zero configuration and zero saved variables

Requirements
------------
  - World of Warcraft 3.3.5a (Interface 30300)

Installation
------------
1. Place the "AutoRepBar" folder inside:
   <WoW Folder>\Interface\AddOns\
2. Make sure AutoRepBar is enabled on the character select screen.
3. Gain reputation with any faction in-game to see the watched bar switch
   automatically.

Notes
-----
  - If multiple reputation messages fire at once (e.g., capital city
    spillover), the last faction message received wins.
  - Collapsed faction headers that are expanded to find a child faction
    will remain expanded in the Reputation window.