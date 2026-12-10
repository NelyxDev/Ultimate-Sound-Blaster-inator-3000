# Ultimate Sound Blaster-inator 3000

A local-first audio player with MIDI playback, SoundFont support and audio visualizers.

> **Status:** Pre-alpha  
> **Current version:** 0.1.0-pre-alpha

## Features

- Local audio library.
- Audio playback controls.
- Shuffle and repeat modes.
- Audio visualizers:
  - Spectrum bars
  - Waveform
  - Mirror waveform
  - Oscilloscope
  - Radial spectrum
- MIDI playback powered by SpessaSynth.
- Built-in TimGM6mb SoundFont.
- Optional external SoundFont support.
- Browser-based storage using IndexedDB.

## Getting Started

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Add your audio files to the library.
4. For MIDI playback, an internet connection is currently required to load SpessaSynth.

No account or external audio upload is required.

## Supported Formats

Audio format support depends on your browser and its codecs.

Common formats include:

- MP3
- WAV
- OGG
- FLAC
- M4A
- AAC
- Opus
- AIFF

MIDI files are supported through SpessaSynth.

## Privacy

Audio files are processed locally in the browser.

The application uses IndexedDB to store its library data. MIDI playback currently loads its synthesizer dependencies from a CDN.

## Current Limitations

- MIDI playback currently requires an internet connection.
- Browser codec support varies.
- The project is still under active development.
- Themes just change colors
- The application has not yet been extensively tested across all browsers and mobile devices.
- Overall unstable experience compared to other media players

## Third-Party Software and Assets

- **SpessaSynth** — MIDI synthesis library, Apache-2.0.
- **TimGM6mb** — General MIDI SoundFont, GPL-2.0.

See the `licenses/` directory for additional information and notices.

## Development

This project is currently distributed as a single HTML application.

Future versions may introduce a modular structure, improved library management, audio effects and expanded MIDI controls.

## Contributing

Bug reports, suggestions and contributions are welcome.

Please describe bugs with:
- Browser and version
- Operating system
- Steps to reproduce
- Expected behavior
- Actual behavior

## License

The project's licensing information is being reviewed because it includes third-party software and assets under different licenses.
