# Image Processing Fundamentals (OpenCV + NumPy)

Implementations and experiments covering the core operations of digital image processing, with measured results and visual comparisons.

## What's inside

- **Color quantization:** reduces bit depth from 8 bits down to 1 using bit shifts, and measures quality loss with MSE and PSNR.
- **Image scaling with forward vs. inverse mapping:** implemented by hand and compared with OpenCV's `warpAffine`.
- **Smoothing and edge detection:** Gaussian blur at several kernel sizes and sigmas, followed by Sobel and Canny edge detection.
- **Morphology:** binary thresholding and opening, used to count the circles in an image.
- **Sharpening and hybrid images:** low-pass and high-pass filtering, with Einstein/Marilyn hybrid images at several scales and padding modes.

## Results

| Bits | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
|---|---|---|---|---|---|---|---|
| PSNR (dB) | 51.2 | 44.5 | 37.9 | 31.8 | 25.4 | 18.6 | 11.5 |

PSNR drops by about 6 dB for each bit removed. Banding (false contours) becomes visible at 4 bits.

Forward mapping leaves empty (black) pixels when scaling up. Inverse mapping fills every output pixel.

## What broke

- **Colors came out wrong at first.** OpenCV loads images as BGR, while Matplotlib expects RGB. I kept all processing in BGR and converted only for display. The notebook shows the wrong and corrected output side by side.
- **Forward mapping left holes.** Scaling up with forward mapping leaves output pixels that never receive a value. This is the reason inverse mapping is the standard method.

## Files

- `image_processing.ipynb`: all code and results
- `report.pdf`: write-up with figures and analysis
- `outputs/`: every generated image
- Input images (`coffee.png`, `einstein.bmp`, `marilyn.bmp`, `noisy_cameraman.tif`, `circles.png`) are in the repo root so the notebook runs as is.

## Run it

```
pip install opencv-python numpy matplotlib
jupyter notebook image_processing.ipynb
```
