# TELESTO (Telegram Service for Triggernometry Operations)

This plugin allows Triggernometry (and other programs, why not) some means to interact with the game directly.

## How does it work

The plugin starts listening to JSON payloads on HTTP POST on a specific port, and from there it will just execute whatever commands are sent by the external application.

## How to install

You will find the plugin in my Dalamud plugin repository at https://github.com/paissaheavyindustries/Dalamud-Repo! Follow the instructions there on how to use the repository.

## In-game usage and configuration

* Type `/telesto` to open the configuration UI
* General settings
  * "Start endpoint on launch" controls whether the HTTP endpoint is available when the plugin loads or not
  * "HTTP POST endpoint" is the HTTP endpoint

## Documentation

For documentation on how to interact with Telesto, please head over to [[Telesto documentation]].

## Support / Discord

There's a publicly available Discord server for announcements, suggestions, and questions - feel free to join at:

https://discord.gg/6f9MY5