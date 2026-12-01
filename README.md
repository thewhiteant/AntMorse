# AntMorse

AntMorse is a Python command-line tool that encrypts text through the AntCrypt API, converts the encrypted result to Morse code, and either plays the dots and dashes or writes the Morse text to a file.

## Features

- Interactive text encryption and Morse-code conversion
- Audio playback for Morse dots and dashes
- Morse-code output saved to a text file
- Support for letters, numbers, and many common symbols

## Requirements

- Python 3
- `requests`
- `playsound`
- An internet connection for the AntCrypt API

## Installation

```bash
git clone https://github.com/thewhiteant/AntMorse.git
cd AntMorse
python -m pip install requests playsound
```

If `playsound` is unavailable on Linux, install system audio support if needed. For example, on Debian/Ubuntu:

```bash
sudo apt install libgstreamer1.0-dev
python -m pip install playsound
```

## Usage

Run the application from the repository root:

```bash
python Main.py
```

Choose an option:

1. **Encode** — enter text and hear it represented by dot and dash sounds.
2. **Morse File** — enter text and an output filename; the generated Morse code is written to that file.

Keep `Dot.wav` and `Dash.wav` in the repository root alongside `Main.py`.

## Example

```text
1.Encode
2.Morse File
Choose: 1
A Text: Hello
```

The program sends the text to AntCrypt, looks up each returned character in an internal Morse-code dictionary, and plays `Dot.wav` or `Dash.wav` for each dot or dash.

## Project Structure

```text
.
├── Main.py          # Command-line interface and Morse conversion
├── antapi.py        # AntCrypt API requests
├── Dot.wav          # Short dot sound
├── Dash.wav         # Short dash sound
├── AntV/            # Bundled virtual-environment files
└── tempCodeRunnerFile.py
```

## How It Works

1. `Main.py` reads input from the terminal.
2. `antapi.encrypt()` sends the input to the AntCrypt encryption endpoint.
3. The returned text is matched against the Morse-code dictionary.
4. The application prints the Morse code and plays or saves the result.

## Notes

- The AntCrypt endpoint is hosted externally and may become unavailable.
- A normal local Python environment is recommended instead of the bundled `AntV/` directory.
- Unsupported characters may raise a lookup error.
- This project does not currently define a software license.
