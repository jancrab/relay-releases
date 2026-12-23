# Relay for Windows

Relay is a Windows x64 equalizer frontend for Equalizer APO. Equalizer APO remains the audio engine and must already be configured for each output you want to use.

## Install

1. Download [Jancrab.Relay-win-Setup.exe](https://github.com/jancrab/relay-releases/releases/latest/download/Jancrab.Relay-win-Setup.exe) from [Relay releases](https://github.com/jancrab/relay-releases/releases/latest). Compare its SHA-256 with the published checksum. The installer does not have a Windows Authenticode signature.
2. Save your changes and quit Relay and Stream Deck, including their notification icons. Run Setup as your regular user and keep the default installation path. When updating an older version, leave your profiles in place.
3. If you use Stream Deck, install the Relay Live plugin from the release once. Select an approved profile under **My profiles** or create a cycle. Confirm speaker switching only if intended.

## First use

Back up the Equalizer APO configuration directory and note the current Windows output. Pause playback and lower the volume. Close Peace and Configuration Editor before allowing Relay to write the configuration. Avoid running multiple configuration writers.

Open **Import from Peace** or **+ New profile**. With **Edit only** off, select the imported profile under **Equalizer → Profile**. For an empty starter, load an **EQ curve** and save with **Ctrl+S** first.

If the output lacks an **APO** label, choose **Open Equalizer APO** in **Windows playback**. Windows may ask for administrator approval. Select your playback devices in Device Selector (Configurator on older versions), confirm the changes and close the tool. Relay refreshes the list. Restart Windows if prompted.

Choose an output marked **APO**. Open **Assign more profiles** to connect additional saved profiles and imported presets to their outputs, including multiple headphones on the same DAC. Leave unused profiles on **Skip**. Preview creates local working copies of selected presets. Inspect **Preview replacement** and the additional assignments. Confirm **Back up, replace and switch**. This changes the Windows output and the active APO configuration. Test at low volume. Only the main profile starts playing. Selecting an approved profile in **Profile** now switches the Windows output and EQ automatically. **EQ curve** only changes the editor. If a reviewed EQ or device has changed, review the new setup first.

Click the **Relay** logo or name in the upper left to return to the Equalizer from any page.

## Check the active EQ

1. Activate the saved profile and turn EQ on. In **Windows playback**, select its approved stereo output. The **APO** label indicates registration only.
2. Click the waveform **Test EQ** button. Check the output name, pause other audio, and lower the listening volume. **Play quiet test** plays a half-second tone on that output. **Stop** cancels the check. Relay leaves the Windows volume, routing and APO files alone.
3. A green waveform means the last Windows loopback measurement matched the profile at 12 frequencies on both channels. The result expires after 30 seconds. Relay compares the shape of the curve, so it cannot confirm preamp gain, identify the processing software uniquely or measure sound at the ears. It uses no microphone and saves no recording.

If the signal is flat, check the selected device in Equalizer APO and Windows audio enhancements. Windows may capture audio before the EQ. Try a saved profile with a distinct curve. Flat presets, extra routing, channel effects, excessive boosts and unsupported mix formats can prevent a reliable test.

## Comparing EQ on and off

Play a repeatable passage through the Windows default multimedia output. **Spectrum** shows the Windows mix in 31 bands. The line shows the calculated filter response. Toggle **EQ on** or **EQ off** with the approved profile active. Where a signal is present, grey marks show a recent snapshot of the other setting for eight seconds. Different music passages are not directly comparable. The Windows signal can be upstream of APO, so this display cannot prove that the hardware receives the correction. The spectrum uses local render loopback on the Equalizer page. It does not use a microphone or save audio. Turn it off to stop monitoring.

To undo the takeover, pause audio, open **Settings → Windows outputs**, inspect **Preview original and outputs** and restore only if the preview matches your backup. If the file changed unexpectedly, close Relay and review your backup before reopening Peace.

## Updates

From 2.0.3 onward, Relay checks for signed updates once a day while running. No GitHub account or extra command-line tools are needed. Under **Settings → Appearance & updates**, choose **Check and download now** or turn automatic checks off. Once the package is verified, save any changes, close Stream Deck and choose **Restart to update**. Alternatively, fully exit Relay and launch it again. Restart Stream Deck after updating.

Versions up to 2.0.2 need one manual upgrade using the installer linked above.
