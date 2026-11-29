# Changelog

## Unreleased

- Restored left-click access to Quick View on macOS 27. Right-click opens the menu.

## 0.2.10

- Fixed "No route to host" connection failures to Gotify servers on the local network that persisted in 0.2.9. The app bundle is now ad-hoc signed with its bundle identifier, so macOS applies the Local Network permission to the app instead of silently blocking it.

## 0.2.9

- Fixed "No route to host" connection failures to Gotify servers on the local network. The app now declares local network access, so macOS can ask for permission instead of blocking it.
- Fixed the "App Background Activity" notice appearing on every launch when "Launch at login" is enabled.
- Fixed macOS notifications showing an outdated application icon after the icon was changed on the Gotify server.

## 0.2.8

- Clicking a macOS notification now opens the main window and selects the message it came from. Can be turned off with the new "Open main window when a notification is clicked" setting.

## 0.2.7

- Fixed the floating "↑ Top" button covering the delete button of the last message when scrolled to the bottom of the feed.
- Release builds are now universal binaries, so downloads run natively on Intel Macs as well as Apple Silicon.

## 0.2.6

- Added a notification setting to hide the priority suffix from macOS notification titles.
- Fixed live Gotify messages sometimes showing fallback labels like `app:2` instead of the application name in macOS notifications.
