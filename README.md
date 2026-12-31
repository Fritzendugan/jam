# [Jam](https://jam.mdna.in/)

A visual chord guide for playing together. This branch is the self-contained browser build.

- **Play.** Tap the keyboard or fretboard, or choose **Connect MIDI** in desktop Chrome or Edge. A W S E D F T G Y H U J K play chromatic notes from middle C. Esc clears your part only. Jam itself is silent.
- **Share.** Send the link, show the QR or give the six-character code. Anyone with the code can watch or contribute. Keep the host tab open and visible. Use the same version on all devices; refresh older tabs before making a new room.
- **Join in.** Guests start as viewers. Choose **Play along**, enter a short tag and choose a colour. The pencil edits your tag and colour, or lets a guest return to watching. Tap a tag to focus privately. **All** brings back the combined view.
- **Read.** Bright means held or sustained. Older notes fade. A shared note splits into one solid-colour slice per player. Two players get halves; five make a pinwheel. The keyboard shows exact pitches; the neck maps them across all octaves of standard tuning, high E on top. Tap a suggested guitar shape to mark its frets on your own screen. An open circle means play the open string; × means mute. Chord and key estimates are suggestions.
- **Tempo.** The diamond marks the leader. Open the beat strip to hand off as host or vote as a player. A majority of musicians can elect the leader. Auto follows incoming MIDI Clock, or estimates a pulse from evenly spaced strikes. Subdivisions may look like double or half time. Tap instead, or set BPM and choose **Start on 1**. The four-beat display follows the same phase even when joining late. Leadership returns to the host if the leader leaves.
- **Clock out.** Optional in Web MIDI browsers. Select a separate output, avoid feedback and explicitly enable it. This schedules MIDI Timing Clock only (24 pulses per quarter note), not notes or Start/Stop transport. Set your receiving device to external sync and operate its transport yourself. Keep the tab visible; hiding it disarms output. Browser scheduling, network asymmetry and hardware buffers limit accuracy. This is not audio sync.

The v2 preview uses PurrNet Cheetah player-hosted rooms on the shared test relay. A room shares visual note state, player tags, colours, votes and timing. No microphone audio, device names or song recording. See [credits](NOTICE.txt).
