# Colour-Based Object Tracking with OpenCV

A Python project that tracks the largest object of a chosen colour in a live webcam feed. It draws a circle around the object, marks its centre, and prints a simple movement command (`Left`, `Right`, `Front` or `Stop`) based on where the object is in the frame and how large it appears.

The repository also includes a small Tkinter tool for finding the right HSV colour range using sliders.

## Features

- Real-time colour tracking from a webcam using HSV thresholding
- Noise removal with Gaussian blur, erosion and dilation
- Circle and centre-point overlay on the tracked object
- Console commands (`Left`, `Right`, `Front`, `Stop`) from the object's position and size
- HSV calibration tool with sliders, a live mask view and red/green/blue presets

## How It Works (`main.py`)

1. Reads a frame from the webcam and resizes it to 1000 px wide.
2. Applies a Gaussian blur (11x11) to reduce noise.
3. Converts the frame from BGR to HSV.
4. Builds a mask with `cv2.inRange` using a lower and upper HSV bound. The values in the script are hue 95 to 154, saturation 49 to 255 and value 100 to 255, which selects blue to purple tones.
5. Cleans the mask with 2 iterations of erosion and 2 iterations of dilation.
6. Finds external contours and keeps the largest one.
7. Fits a minimum enclosing circle and calculates the centre from image moments.
8. If the radius is above 10 pixels, draws a yellow circle and a red centre dot.
9. Prints a command using the rules below, then shows the frame in a window.

### Command rules

| Condition | Printed output |
|---|---|
| Radius greater than 250 | `stop` |
| Centre x less than 150 | `Right` |
| Centre x greater than 450 | `Left` |
| Centre x between 150 and 450, radius less than 250 | `Front` |

The commands are only printed to the console. No robot or motor control is included.

## HSV Calibration Tool (`colorCalibrationforHSV.py`)

A Tkinter window with sliders for low and high Hue, Saturation and Value. Each slider change takes a fresh webcam frame and shows the resulting black and white mask next to the original image.

- **Reds / Greens / Blues:** preset ranges to start from
- **Print:** prints the current `Low` and `High` values to the console so you can copy them into `main.py`
- **Screenshot:** after pointing the mouse at two corners (3 seconds each), captures that region of the screen and applies the mask to it

## Requirements

- Python 3
- A webcam
- `opencv-python`, `imutils`, `numpy`
- For the calibration tool: `Pillow`, `pyautogui` and Tkinter (included with most Python installs; on Linux you may need `python3-tk`)

## Installation

```bash
git clone https://github.com/muralihari04-afk/Object-tracking-based-on-colour-.git
cd Object-tracking-based-on-colour-
pip install opencv-python imutils numpy Pillow pyautogui
```

## Usage

1. Find your colour range:
   ```bash
   python colorCalibrationforHSV.py
   ```
   Move the sliders until only your object appears white in the mask, then press **Print**.
2. Copy the printed values into the lower and upper colour tuples at the top of `main.py`.
3. Run the tracker:
   ```bash
   python main.py
   ```
4. Press `q` in the video window to quit.

## Project Structure

```
.
├── main.py                    # Colour tracking and command output
├── colorCalibrationforHSV.py  # HSV slider calibration tool
└── README.md
```

## Limitations

- It follows only the largest region inside one colour range, so other objects or backgrounds of a similar colour can confuse it.
- HSV values change with lighting, so the range may need recalibrating.
- The decision thresholds (150, 450 and 250) are fixed pixel values on a 1000 px wide frame, so the "centre" zone is not centred. Adjust them for your set-up.
- The variables in `main.py` are named `redLower` and `redUpper`, but their current values select blue to purple. Rename or recalibrate for other colours.
- There is no check that the camera frame was read successfully, and a zero-area contour could cause a division by zero when the centre is calculated.

## Future Improvements

- Handle red, which wraps around the hue scale, with two HSV ranges
- Make the left and right zones relative to the frame width
- Add error handling for a missing camera or an empty contour
- Draw a trail of the object's recent positions
- Send the commands to a robot or motor controller


## Author

**Murali Hariharan**
- GitHub: [muralihari04-afk](https://github.com/muralihari04-afk)
- LinkedIn: [Murali Hariharan](https://www.linkedin.com/in/murali-hariharan-01299b257)
