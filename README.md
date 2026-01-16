# ASCII Art Video Player

A Python application that converts and plays videos as ASCII art directly in your terminal. Watch your favorite videos transformed into text-based art!

## Features

- ✨ Converts video frames to ASCII art in real-time
- 🎬 Plays any video format supported by OpenCV
- ⚙️ Customizable terminal width for different display sizes
- 🎯 Adjustable FPS for playback speed control

## Installation

Install required dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Run the script:
```bash
python main.py
```

You'll be prompted to enter:
1. **Video file path** - Path to your video file (e.g., `vid.mp4`)
2. **Terminal width** (optional) - Default is 80, try 120-150 for wider displays
3. **FPS** (optional) - Leave empty to use the video's original FPS

Press `Ctrl+C` to stop playback at any time.

## How It Works

The program uses OpenCV to read video frames, converts them to grayscale, and maps pixel brightness values to ASCII characters. Brighter pixels use denser characters (`@`, `%`, `#`) while darker pixels use lighter ones (`.`, `:`, `-`, or space).

## Requirements

- Python 3.7+
- OpenCV (cv2)
- NumPy

## Tips

- For better viewing experience, maximize your terminal window
- Use a monospace font for best results
- Smaller terminal widths process faster but show less detail
- Try different videos to see varying effects!

## License

See LICENSE file for details.
