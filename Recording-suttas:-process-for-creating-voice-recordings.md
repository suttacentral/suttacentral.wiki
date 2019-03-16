### Background

Since SC Voice we have audio support. Now we can add human-read audio.

Here I will document the process so it can be standardized and referred back to, especially if others continue this.

### Equipment

- Mic: Rode Procaster
- Preamp: Scarlett 2i2 Focusrite
- Software: Audacity (on Ubuntu)

### Space

- Ensure recording environment is silent from external noise and internal reflections.

### Reading

- Revise translations during reading.
- Only read sutta title, not numbers, vaggas, etc. (Let system handle these.)
- Do both Pali and English.

### Processing

- Create `flac` files on Audacity.
- Apply noise reduction and compression.
- Use [Aeneas](https://www.readbeyond.it/aeneas/) to create JSON timing map for segments.
- Segment `flac` files based on JSON map (for web).
- Convert both full and segmented files to `opus` with `mka` (matroska) or `ogg` container.

### Preservation

- Maintain archive of:
  1. raw `flac` files (whole), and
  2. processed `opus` files (whole and segmented).
- Keep multiple copies locally and and online, eg. internet archive.
- Determine ideal source of long-term storage online—maybe serve from internet archive?

### Naming

- File names should be fully explicit, i.e. don’t rely on folders.
- File names follow: language iso/author/reader/sutta number, eg. `en/sujato/mn1`
- Separate segment numbers with colon, eg. `en/sujato/sujato/sn1.1:1`
