# OpenCV Practice

OpenCV practice exercises in Python. I'm a robot and vision engineer in factory automation (robots, PLCs, vision systems). These exercises build computer vision skills step by step, starting with loading and showing a single image.

## Exercises

| Day | File | Task | Practiced |
|-----|------|------|-----------|
| 1 | [blue_detection.py](Day1/blue_detection.py) | Load an image of a blue circle and show it in a window (first step toward blue detection) | `cv2.imread`, `cv2.imshow`, `cv2.waitKey` |

## Setup

Run these in a terminal from this folder (`01 OpenCV`). You only need to do this once.

```
python -m venv .venv
.venv\Scripts\python.exe -m pip install opencv-python
```

## How to run

The script looks for its image in the current folder, so go into the day's folder first.

```
cd Day1
..\.venv\Scripts\python.exe blue_detection.py
```

Press any key in the image window to close it.

## Practice images

Day 1 uses `circle_blue0.png`, a 28 x 28 pixel image. It comes from a larger set of circles, rectangles and triangles in blue, green and red. The full set is in the `shapes` folder on my computer and is not uploaded to GitHub.
