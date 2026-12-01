# AntMorse

AntMorse is a small Python command-line utility that encrypts text through the AntCrypt API, converts the returned text to Morse code, and either plays the corresponding dot/dash sounds or writes the Morse string to a file.

## Features

- Interactive text-to-Morse conversion
- Audio playback for dots and dashes
- Morse code output saved to a text file
- Support for letters, numbers, and many common symbols

## Requirements

- Python 3
- The `requests` and `playsound` packages
- An internet connection for the AntCrypt API

## Installation

```bash
git clone https://github.com/thewhiteant/AntMorse.git
cd AntMorse
python -m pip install requests playsound
```

## Usage

Run the program from the repository root:

```bash
python Main.py
```

Choose one of the available options:

1. **Encode** — enter text to encrypt and play its Morse code as audio.
2. **Morse File** — enter a text and output filename. The generated Morse code is written to the specified file.

The sound files `Dot.wav` and `Dash.wav` must remain beside `Main.py` so that the playback paths resolve correctly.

## How It Works

`Main.py` sends the entered text to `antapi.py`, which calls the AntCrypt encryption endpoint. The returned characters are looked up in an internal Morse code dictionary; dots and dashes are then played using `Dot.wav` or `Dash.wav`.

## Project Files

- `Main.py` — command-line interface and Morse code playback/output logic
- `antapi.py` — AntCrypt API helper functions
- `Dot.wav` — audio for a Morse dot
- `Dash.wav` — audio for a Morse dash
- `AntV/` — bundled Python virtual environment

## Notes

- The AntCrypt API endpoint used by this project is hosted externally and may not be available permanently.
- Bundled virtual-environment files are included for convenience; a normal Python environment installation is recommended for most users.
- Unsupported characters may raise a dictionary lookup error.
