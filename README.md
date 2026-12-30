# Riptide Pulse

Riptide Pulse by Florinde is a Windows mixer for PC VRChat. It can send music and microphone levels to avatar emissions while keeping the voice chat mix separate. The current build is a private beta.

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

## Beta

Testers receive a Windows build and Unity integration separately. Keep license keys, product tokens and private audio out of issue reports. Include the Riptide version, Windows version, selected source types, and steps to reproduce the issue.

[Explore the version history](CHANGELOG.md)

