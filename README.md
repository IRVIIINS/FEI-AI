# FEI-AI

Live face detection from a webcam, in Python with OpenCV. It draws a box around every face it sees.

## Run it

```bash
python3 -m pip install opencv-python
python3 FacialDetection.py
```

Press **Q** to quit. Your Mac or PC will ask for camera permission the first time.

## What was done

| File | Job |
|---|---|
| `FacialDetection.py` | opens the webcam, runs the loop and shows the window |
| `FacialRecognition.py` | loads the face model and draws the boxes |
| `haarcascade_frontalface_default.xml` | OpenCV's pretrained face model |
| `ReactionRecognition.py` | empty for now, planned for expressions |

Each frame is turned to grayscale, then checked by a Haar cascade. A cascade is a chain of quick light-and-dark tests. Most of the picture fails the first test, which is why it runs live without a neural network.

| Setting | Value | If you raise it |
|---|---|---|
| `scaleFactor` | 1.1 | faster, but misses more faces |
| `minNeighbors` | 5 | fewer false boxes |
| `minSize` | 50 x 50 | ignores small, faraway faces |

This finds *a* face. It doesn't know *whose* face it is.

## Next steps

- Crop each face and classify the expression with a small CNN.
- Handle side profiles, which this model misses.
