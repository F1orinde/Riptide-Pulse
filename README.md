# Riptide Pulse

Riptide Pulse by Florinde is a Windows mixer for PC VRChat. It can send music and microphone levels to avatar emissions while keeping the voice chat mix separate. The Windows beta requires a tester license.

## What other players hear and see

| Goal | Voice chat | Avatar |
| --- | --- | --- |
| Speak without sharing music | Mic | Music |
| Share a song and talk over it | Mic and music | Music |
| Make an avatar react to speech | Mic | Mic |

Use separate input rows for the microphone and music player. **Mic only** temporarily removes the other rows from the outgoing voice mix. **Restore mix** brings them back. Music already mixed into your mic upstream cannot be separated.

The avatar receives bass, mid and treble levels over local OSC. To share the mix through voice chat, choose a virtual cable as the destination in Riptide and its matching recording input in VRChat. Muting VRChat leaves capture running. Click **Stop** in Riptide to release the sources.

## Quick start for testers

1. Start your mic and music player, then choose **Refresh sources** in Riptide. Select your microphone in the first row and your player in the second.
2. Check **Avatar** for the sources that should drive the colors. For visuals alone, leave **Voice chat destination** off.
3. Enable OSC in VRChat. On a configured avatar, enable **Colors > Mic Reactive**. Press **Start** and watch the three meters while playing music.
4. To share audio, stop the mixer, select your cable and check **Voice chat** on the rows you want people to hear. With VB-CABLE, select **CABLE Input** in Riptide and **CABLE Output** as the VRChat microphone. Start at low volume.

Browser capture can include calls or audio from other tabs. Choose a dedicated player when privacy matters.

## Try Tidal Wave

Open **Glow**, choose **Tidal Wave** and click **Preview**. Adjust wave height, speed, sensitivity, smoothing and direction. Pick separate **Level bars** colors or enable **Sync level bars to glow**, then click **Save**. These settings affect the desktop window only. Your avatar and audio routing stay unchanged.

## Update the Windows app

[Get the licensed beta for Windows x64](https://github.com/F1orinde/Riptide-Pulse/releases/tag/v1.9.4-beta)

For 1.9.0 or older, close the mixer and download the new EXE once. Put it in a writable local folder. Existing avatar setups do not need another Unity import for this update.

Starting with 1.9.1, the beta checks GitHub at launch. Open **Updates** in the header or tray menu to check manually or turn off launch checks. An update check requests a public version notice from GitHub. No audio, activation key or machine fingerprint is sent to GitHub.

When **Update!** appears, open it and click **Update now**. On 1.9.1 and 1.9.2, stop the mixer first. Starting with 1.9.3, you can confirm stopping audio directly in the update window. Riptide downloads the replacement EXE, verifies it against the signed notice and restarts. Capture stays off until you press Start. The updater keeps a versioned .previous- backup in the same folder. If you need to roll back, exit Riptide, move the new EXE aside and rename the backup to the original filename.

The release notice is signed. The Windows executable does not have an Authenticode signature.

## Beta

Testers receive their license key and Unity integration separately. Keep license keys, product tokens and private audio out of issue reports. Include the Riptide version, Windows version, selected source types, and steps to reproduce the issue.

[Explore the version history](CHANGELOG.md)
