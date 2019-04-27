### Background

Since SC Voice we have audio support. Now we can add human-read audio.

### Equipment
- Mic: Rode Procaster
- Preamp: Triton Audio FetHead, needed if using a dynamic mic like the Procaster
- Sound Device: Scarlett 2i2 Focusrite

### Recording Software
- Audacity on Ubuntu
- Install jackd for realtime kernel / process niceness modifications

### Space
- Ensure recording environment is silent from external noise and internal reflections.
- Block all sound leakage points e.g. windows and construct a booth. Cf. [Booth Junky](https://www.youtube.com/playlist?list=PLzEW-dm_vsRv6mOXrHdn1yby0UXZFftKw)
- Note audio book recording techniques Cf. [Open Book Audio](https://www.youtube.com/channel/UCTzUDuBF-HyouzAaS95Uorw)

### Reading
- Revise translations during reading.
- Only read sutta title, not numbers, vaggas, etc. (Let system handle these.)
- Do both Pali and English.
- Check for clipping, plosives, any movement noises and modify recording technique accordingly
- Export `flac` files from Audacity at lossless with compression maximum
- Sampling Rate: 48000Hz
- Naming convention as per Naming section below
- Perhaps create all empty .flac files beforehand and then they just get overwitten in Audacity.

### Naming
- File names should be fully explicit, i.e. don’t rely on folders.
    1. File names follow:  `/[iso-lang]/[nikaya]/[nikaya][chapter]/[nikaya][chapter].[suttanumber]-[iso-lang]-[author]-[reader]` for full sutta e.g. `/pli/sn/sn1/sn1.60-pli-mahasangiti-sujato.webm`
    2. Separate segment numbers with underscore, eg. `/[iso-lang]/[nikaya]/[nikaya][chapter]/[nikaya][chapter].[suttanumber]/[nikaya][chapter].[suttanumber]_[segment].[subsegment]` e.g. `/pli/sn/sn1/sn1.9/sn1.9_2.1.webm`

### Preservation
- Maintain archive of:
  1. raw `flac` files:
    * whole sutta recording pre-processing at `https://github.com/sujato`
    * whole sutta post-processing at `https://sc-flac-store.sgp1.digitaloceanspaces.com`
    * Use https://cyberduck.io or Amazon S3 CLI and s3cmd for writing to this
  2. Processed .webm `opus` files (whole sutta and segmented) in DigitalOcean object storage

### Storage for in-progress work / Transport
- Store in-progress github at https://github.com/sujato/sc-audio/tree/master/flac
- Store in progress files in bucket provider. Digital Ocean chosen presently but may change.


### Example URLs for in-progress files ###
#### Initial Recording ####
`https://github.com/sujato/`
`https://raw.githubusercontent.com/sujato/sc-audio/master/flac/en/sn/sn1/sn1.43-en-sujato-sujato.flac`
#### Full Opus: ####
`https://sc-opus-store.sgp1.digitaloceanspaces.com/pli/sn/sn1/sn1.9-pli-mahasangiti-sujato.webm`
#### Processed FLAC ####
`https://sc-flac-store.sgp1.cdn.digitaloceanspaces.com/en/sn/sn1/sn1.60-en-sujato-sujato.flac`
#### Segmented Opus: ####
`https://sc-opus-store.sgp1.cdn.digitaloceanspaces.com/pli/sn/sn1/sn1.58/sn1.58_2.1.webm`
#### JSON Aeneas Map file: ####
`https://sc-opus-store.sgp1.cdn.digitaloceanspaces.com/en/sn/sn1/sn1.09-en-sujato-sujato.json`
#### Srt Subtitle File with sutta segment as text for possible adjustment using aegsub 'sn1.58_2.1' as text: ####
`https://sc-opus-store.sgp1.cdn.digitaloceanspaces.com/en/sn/sn1/sn1.09-en-sujato-sujato.srt`
#### WebVTT Subtitle File with sutta segment as text for possible adjustment using aegsub 'sn1.58_2.1' as text: ####
`https://sc-opus-store.sgp1.cdn.digitaloceanspaces.com/en/sn/sn1/sn1.09-en-sujato-sujato.vtt`

#### Aeneas Adjustment URLs ####
`https://sc-mp3-store.sfo2.digitaloceanspaces.com/en/sn/sn1/sn1.14-en-sujato-sujato.html`
#### Aeneas Adjustment MP3 Files ####
`https://sc-mp3-store.sfo2.digitaloceanspaces.com/en/sn/sn1/sn1.14-en-sujato-sujato.mp3`


### Processing
-  Use [Aeneas](https://www.readbeyond.it/aeneas/) to create JSON timing map for segments.
-  Postprocessing and encoding using node.js:
    * ffmpeg transcode FLAC to WAV 32-bit little endian mono s32le
    * ffmpeg normalize EBUR128 to -23 LUFS, 11 LU, -2dB peak baseline for further processing
    * Tune equaliser reafireq VST (not needed presently) Cf. [Recording an Audiobook - Episode 4 - EQ](https://www.youtube.com/watch?v=SbrDcEv-rvI&t=420s) (not really needed presently)
    * Noise reduction RX7 Editor - Voice Noise Removal plugin for removing any self-noise: [Izotope RX7](https://splice.com/plugins/9727-rx-7-standard-vst-au-by-izotope) (paid, industry standard, batch processing. Breath removal, de-esser seems not as good as below). rnnoise, sox noise removal, reafir subtract VST also work but produce artifacts.
    * (Floorfish Expander VST)[https://www.kvraudio.com/product/floorfish_by_digitalfishphones] (Free) Breath removal, is a kind of noise floor plugin
    * (Floorfish De-esser VST)[https://www.kvraudio.com/product/spitfish_by_digitalfishphones] (Free) Good de-esser.
    * ffmpeg normalize EBUR128 to -17 LUFS, 10.5 LU, -0.5dB peak Cf. [Normalisation Debate](https://auphonic.com/blog/2013/01/07/loudness-targets-mobile-audio-podcasts-radio-tv/)

- Segment files based on JSON map (for web).
  1. Sort out silences between segments for flow and trim end + beginning silences accordingly
  2. Transcode sutta and segment. See [Encoding results](https://www.xaprb.com/blog/2016/02/21/best-itunes-mp3-format/) and [Opus for audiobook](http://zderadicka.eu/opus-audio-codec-for-audio-books-and-more/):
    * Using ffmpeg static >= 4.1.3:
    * .webm opus 52kbps 20Khz cvbr mono quality 10:

    `ffmpeg -i in_file -acodec libopus -b:a 52k -ar 24000 -cutoff 20000 -vbr constrained -application audio -compression_level 10 -f webm out_file.webm `
    * .mp3 mono vbr 64kbps-96kbs just for aeneas tweak tool:

     `ffmpeg -i in_file -acodec:a libmp3lame -ar 22050 -qscale:a 1 out_file.mp3`

