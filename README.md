# Relay for Windows

Relay is a Windows x64 equalizer frontend for Equalizer APO. Equalizer APO remains the audio engine and must already be configured for each output you want to use.

## Install

1. Download [Jancrab.Relay-win-Setup.exe](https://github.com/jancrab/relay-releases/releases/latest/download/Jancrab.Relay-win-Setup.exe) from [Relay releases](https://github.com/jancrab/relay-releases/releases/latest). Compare its SHA-256 with the published checksum. The installer does not have a Windows Authenticode signature.
2. Save your changes and quit Relay and Stream Deck, including their notification icons. Run Setup as your regular user and keep the default installation path. When updating an older version, leave your profiles in place.
3. If you use Stream Deck, install the Relay Live plugin from the release once. Select an approved profile under **My profiles** or create a cycle. Confirm speaker switching only if intended.

## First use

Back up the Equalizer APO configuration directory and note the current Windows output. Pause playback and lower the volume. Close Peace and Configuration Editor before allowing Relay to write the configuration. Avoid running multiple configuration writers.

Open **Import from Peace** or **+ New profile**. With **Edit only** off, select your profile on the left. Choose the output marked **APO**, inspect **Preview replacement**, then confirm **Back up, replace and switch**. This changes the Windows output and the active APO configuration. Test at low volume. You can assign more than one profile to the same output.

To undo the takeover, pause audio, open **Settings → Windows outputs**, inspect **Preview original and outputs** and restore only if the preview matches your backup. If the file changed unexpectedly, close Relay and review your backup before reopening Peace.

## Updates

From 2.0.3 onward, Relay checks for signed updates once a day while running. No GitHub account or extra command-line tools are needed. Under **Settings → Appearance & updates**, choose **Check and download now** or turn automatic checks off. Once the package is verified, save any changes, close Stream Deck and choose **Restart to update**. Alternatively, fully exit Relay and launch it again. Restart Stream Deck after updating.

Versions up to 2.0.2 need one manual upgrade using the installer linked above.
