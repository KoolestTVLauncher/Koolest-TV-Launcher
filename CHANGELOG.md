# Changelog

All notable changes to Koolest TV Launcher. The full notes for each version are on the [Releases](https://github.com/KoolestTVLauncher/Koolest-TV-Launcher/releases) page. Versions follow [Semantic Versioning](https://semver.org).

## [Unreleased]

- Home gestures on Android TV can be handled by the system or a remote button mapper, and Koolest leaves recent apps open.

## [2.7.0] - 2026-11-11

- Apps with several home-screen channels (SmartTube's Subscriptions, Recommendations, History) get a row per channel, named "App · Channel". Settings → Home screen → Rows → the app → Channels turns each one on or off; channels the TV hides start off. The rows move together with the app, or on their own with Move channels separately (#19).
- The top bar and the menu are real glass: they show what's behind them as it moves, with no delay. The home screen and settings run smoothly on slower TVs: on a TCL Google TV, janky frames on the home screen fell from 25 % to 2 % (#50, #54).
- Light theme: pictures keep their colours under softer, eased fades, text over them gets a soft glow, and the menu's icons keep full colour (#52).
- Remote buttons that send the same key code are told apart. Settings → This TV → Smooth volume, off by default, changes the volume smoothly while Volume is held, with a warning about what it costs before it turns on (#46).
- The PIN lock also covers the Wi-Fi and Android settings icons, and a remote button set to Android settings (#42).
- In-app updates use the TV's own installer when the confirm screen is missing (#40).
- Continue watching ignores junk episode numbers, reads times given in seconds, and keeps channel cards in the app's order (#38).
- Home and Continue watching work on more TVs (#34).
- No crash after a theme change or from pictures too big for memory (#36).
- The dark fades painted over photo wallpapers are dithered, so they don't show bands (#44).

## [2.6.0] - 2026-11-06

- The remote's Menu button opens the app menu, the same one as holding OK.
- All apps has an app menu too: put first in row, add to the menu, App info, Uninstall.
- Uninstall in the home row's app menu.
- Remote buttons (Settings → Remote buttons): Koolest learns any remote's buttons when you press them and lets you choose what each one does (open an app, All apps, Search, Koolest settings, screensaver, Android settings, nothing), only in Koolest or everywhere. Unnamed buttons are named when added; Reset all buttons undoes everything.
- Settings → Continue Watching → Shows per app: 5, 10 or 15 shows from each app (#18).
- Home stops a video still playing behind the home screen; music keeps playing (#23).
- Music playing on the TV itself keeps the TV awake (#24).
- Preview starts the Gallery screensaver by hand on TVs that ignore the request (#28).
- Settings → About: version, maker, license, QR codes to support Koolest and to the website and GitHub. What's new opens once after an update (#31).

## [2.5.1] - 2026-10-27

- App names follow Koolest's language, from each app's own translations.
- Input tiles show the names you gave inputs in the TV's settings; plain ports use the language's digits.
- Persian uses Persian letters only, with no hamza.

## [2.5.0] - 2026-10-27

- Added French and Persian (right to left, Persian digits) in Settings → Look → Language.
- The Home button now covers whichever home screen the TV ships, not only Google TV's. Phone apps installed on the TV show in the apps row.
- Default home says Yes only when Home really opens Koolest.
- Koolest starts on your first app.
- Fixed Back on Android 16, the daily update check jumping to the Updates row, and crashes when opening an uninstalled app or a missing settings page.

## [2.4.0] - 2026-10-26

- Now playing and the Persian (Shamsi) date in the top bar.
- Reorder or hide rows; screensaver timing; both calendars in one tile.
- The glass shows what is really behind it, and items fade as they slide under the menu.
- Fixed the background stretching between items and the focus light sweep stopping short.

## [2.3.0] - 2026-10-26

- Liquid Glass design: real glass on the top bar and menu, settings as a floating card, and a sweep of light on focus.
- Softer light mode.

## [2.2.0] - 2026-10-25

- New screensaver with a glass clock, calendars, weather and Now Playing; 21 paintings.
- Unsplash photos are chosen to suit the theme.

## [2.1.1] - 2026-10-25

- **Keep Home working** and **Only launcher** connect only when the TV says debugging is on.
- Koolest stops if the debugging connection sends something unexpected.

## [2.1.0] - 2026-10-25

- Added **Keep Home working** and **Only launcher**, which do the adb setup from the remote.

## [2.0.0] - 2026-10-21

- New glass design, All apps with a segmented sort control, and Unsplash wallpapers.

[Unreleased]: https://github.com/KoolestTVLauncher/Koolest-TV-Launcher/compare/v2.7.0...HEAD
[2.7.0]: https://github.com/KoolestTVLauncher/Koolest-TV-Launcher/releases/tag/v2.7.0
[2.6.0]: https://github.com/KoolestTVLauncher/Koolest-TV-Launcher/releases/tag/v2.6.0
[2.5.1]: https://github.com/KoolestTVLauncher/Koolest-TV-Launcher/releases/tag/v2.5.1
[2.5.0]: https://github.com/KoolestTVLauncher/Koolest-TV-Launcher/releases/tag/v2.5.0
[2.4.0]: https://github.com/KoolestTVLauncher/Koolest-TV-Launcher/releases/tag/v2.4.0
[2.3.0]: https://github.com/KoolestTVLauncher/Koolest-TV-Launcher/releases/tag/v2.3.0
[2.2.0]: https://github.com/KoolestTVLauncher/Koolest-TV-Launcher/releases/tag/v2.2.0
[2.1.1]: https://github.com/KoolestTVLauncher/Koolest-TV-Launcher/releases/tag/v2.1.1
[2.1.0]: https://github.com/KoolestTVLauncher/Koolest-TV-Launcher/releases/tag/v2.1.0
[2.0.0]: https://github.com/KoolestTVLauncher/Koolest-TV-Launcher/releases/tag/v2.0.0
