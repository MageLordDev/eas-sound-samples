# Piano Sound Samples (Standardized)

Standardized collection of piano 88-key sound samples with staff and keyboard images.

**Original source:** [Leethring/piano-sound-samples](https://github.com/Leethring/piano-sound-samples) (MIT License)

## Changes in this version

- File names converted to **Scientific Pitch Notation** (A0 – C8)
- Sharps use `#` (e.g. `C#4`), flats use `b` (e.g. `Db4`)
- All sample paths collected in `notes.json`
- Organized under `samples/piano/`
- Instrument name standardized as "Acoustic Grand Piano" / "piano"

## Structure

```
samples/piano/
  A0.mp3          # audio
  A0.png          # staff (MuseScore)
  A0.jpg          # keyboard screenshot (when available)
  A0.mscz         # MuseScore source
  ...
notes.json        # complete mapping of every note → file paths + MIDI number
```

## notes.json

Contains for each note:

- `note` – standard name (A0, C#4, Bb3, …)
- `midi` – MIDI note number
- `original` – original filename base from the source repo
- `files` – relative paths for available extensions (mp3, png, jpg, mscz)

## Usage example

```python
import json
with open("notes.json") as f:
    data = json.load(f)

# Get middle C
c4 = next(n for n in data["notes"] if n["note"] == "C4")
print(c4["files"]["mp3"])   # samples/piano/C4.mp3
print(c4["midi"])           # 60
```

## License

MIT (same as original)

## Additional Instruments (Orchestra Samples)

The `instruments/` folder contains Philharmonia-style multi-sample libraries for:

- banjo, bass clarinet, bassoon, cello, clarinet
- contrabassoon, double bass, flute, guitar, mandolin
- oboe, percussion, saxophone, trombone, trumpet
- viola, violin

Each instrument is provided as a separate `.zip`.  
See `instruments/notes.json` for the full mapping of note → sample files (including dynamics, duration and articulation).

