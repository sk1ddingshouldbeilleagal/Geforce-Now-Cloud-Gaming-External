# GFN Aimbot — External / Vision-based

External screen-capture aimbot for cloud-streamed Fortnite (GeForce NOW).
No injection. No memory reads. Reads pixels only.

## Stack
Python 3.11, Windows 11 x64, BitBlt capture, OpenCV HSV detection, SendInput aim.

## Setup
pip install -r requirements.txt
python main.py


## Before first run
1. Open `config.py`.
2. Set `target_window_title` to whatever the GFN stream window is called on your machine.
3. Calibrate `outline_hsv_lower` / `outline_hsv_upper` to the actual outline colour
   your stream is showing — run `python detect.py --calibrate` (not yet written, see below).
4. Measure `pixels_per_360` manually in the stream window and fill it.
   Until set, aim output is gated.

## Hotkeys
| Key | Action              |
|-----|---------------------|
| Mouse4 (XBUTTON1) | Hold to aim |
| F1  | Toggle menu         |
| F10 | Exit                |

## Missing calibration tool
`detect.py --calibrate` — HSV picker + contour preview against a live frame.
Not in this build. Run `python detect.py` with a frame saved to disk and inspect
the mask manually with `cv2.imshow` to tune the bounds.
