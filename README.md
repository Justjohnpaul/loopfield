# Loopfield

[**Launch Loopfield in your browser**](https://justjohnpaul.github.io/loopfield/)

Loopfield generates MIDI loops that share a key, scale and chord progression. Start with any instrument, build the other parts around it, then export individual MIDI clips or the whole arrangement to your DAW.

![Loopfield showing a four-bar piano part with 48 notes in the piano roll](docs/screenshots/piano.png)

## Build your first loop

1. Choose a genre, key, scale and loop length. Pick a preset progression or change individual chords using the menus above the piano roll.
2. Select **Piano** and click **Generate**. Press **Play** to hear it loop.
3. Switch to **Bass** and click **Generate**. The bass follows the same chords while the piano keeps playing.
4. Use **Solo** to hear the selected instrument or **All parts** to hear the mix. Click **Regenerate** to try another take or **Clear** to remove that part. Both keep the playhead moving.
5. Click **Undo** to bring back a previous take.

![The same session with Bass selected, eight bass notes visible and the piano part retained](docs/screenshots/bass.png)

## Shape the arrangement

| Control | Options |
| --- | --- |
| Instruments | Piano, Bass, Lead, Arpeggio, Pad |
| Genres | Lo-fi, House, Trap, Synthwave, Pop |
| Harmony | 12 keys, major or minor, preset or custom progressions |
| Timing | 40–240 BPM, 2, 4 or 8 bars in 4/4 |

Changing the key, scale or chords updates every existing part. Changing genre sets the tempo and influences future generations. In an eight-bar loop, the four chord choices repeat for the second half.

## Export to your DAW

- **Export MIDI** downloads the selected instrument as a .mid file.
- **Export all** downloads one multitrack MIDI file with a separate track for each generated instrument.
- **Drag MIDI** lets you drag the selected clip into compatible DAWs. If the drop fails, download the file and import it from your computer.

MIDI contains note and timing data. Assign instruments in your DAW to choose the final sounds.

## Run locally

Download the repository and open **index.html** in a modern browser. No installation, build process or server is required.

Loopfield generates notes and previews audio on your device. It saves the current session in browser storage when available. The hosted app and a local copy use separate storage, so export any parts you want to keep before switching devices or clearing browser data.

## Support

If Loopfield helped you start a track, [buy me a coffee](https://buymeacoffee.com/justjohnpaul).
