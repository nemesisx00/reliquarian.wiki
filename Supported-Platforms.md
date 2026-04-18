# Supported Platforms

- [x] [Battle.Net](#battle.net)
- [x] [Epic Games Store](#epic-games-store)
- [x] [GOG](#gog)
- [ ] [Playstation Network](#playstation-network)
- [x] [RetroAchievements](#retroachievements)
- [x] [RPCS3](#rpcs3)
- [ ] [shadPS4](#shadps4)
- [x] [Steam](#steam)
- [ ] [XBox Live](#xbox-live)

## [Battle.Net](https://shop.battle.net/)

Only some of the Battle.Net APIs provide access to user-specific data.

### Diablo III

Not yet implemented.

### StarCraft II

Provides access to a wide selection of profile data, including: Highest campaign difficulty completed, current PVP league statistics, aggregate global league statistics, achievements data.

Unfortunately, it seems that the data returned from the achievements endpoints is corrupted in some way. According to information available online, this corruption appears to have occurred years ago and Blizzard does not seem to be interested in taking steps to resolve it. As such, Reliquarian simply retrieves the full set of achievements data without attempting to organize it into categories. If the data on Blizzard's servers gets fixed some day, this will be updated to be organized more similarly to the in-game StarCraft II UI.

### World of Warcraft

Not yet implemented.

### World of Warcraft (Classic)

Not yet implemented.

## [Epic Games Store](https://store.epicgames.com)

Currently, the Epic Games Store API is accessed without requiring authentication. This means that you will need to set your user profile's visibility to public in order for Reliquarian to retrieve achievements data.

## [GOG](https://gog.com)

The GOG API requires authentication and, while GOG has implemented an OAuth2 Authorization Flow, their implementation is somewhat non-standard. This is most likely because the APIs were designed primarily to interact with their proprietary GOG Galaxy client software. The biggest limitation is that the redirect URL cannot be changed. This means that the standard OAuth2 authentication method implemented in Reliquarian cannot be used to authenticate with GOG.

### Authentication Process

1. Click a refresh button for the GOG profile or on a GOG game view within Reliquarian. If you do not already have a valid session, Reliquarian will open a tab in your default web browser.
2. Log in to GOG according to the normal web login process.
3. Once logged in, the browser will redirect to a blank page. Select the entire URL from the location bar, copy it, and then paste that full URL into the text box in Reliquarian.
4. If the authentication process completed successfully, you will be able to refresh the games list and achievements for individual games.

## [Playstation Network](https://www.playstation.com/playstation-network)

Not yet implemented.

## [RetroAchievements](https://retroachievements.org)

In order to access your user profile from RetroAchievements, you will need to generate your own API key through the RetroAchievements user settings page. Enter your username and API key into their respective fields in the Reliquarian settings.

## [RPCS3](https://rpcs3.net)

Set the desired Account ID and the file path to the RPCS3 data directory in the Reliquarian settings.

Reliquarian reads all the trophy data from every file it can find within the game data directories.

## [shadPS4](https://shadps4.net)

Not yet implemented.

## [Steam](https://store.steampowered.com)

In order to access your achievements data from Steam, you will need to generate your own API key at [https://steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey).

Set your Steam ID and API key into the Reliquarian settings. The Steam ID is expected to be in the SteamID64 format.

## [XBox Live](https://www.xbox.com/live)

Not yet implemented.