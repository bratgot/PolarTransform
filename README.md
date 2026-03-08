# PolarTransform

A high-fidelity polar coordinate transform gizmo for Nuke, built with BlinkScript for GPU-accelerated performance.

## What It Does

PolarTransform maps between Cartesian and Polar coordinate spaces — essentially unrolling concentric rings into flat scanlines and back again. This lets you use standard linear operations (blurs, transforms, etc.) as radial or angular modifiers without expensive per-pixel rotation matrices.

**Rect → Polar (Unwrap):** Converts a rectangular image into polar space.  
**Polar → Rect (Restore):** Converts it back.

## Features

- **GPU accelerated** via BlinkScript (with CPU fallback)
- **4 filter modes:** Nearest, Bilinear, Bicubic (Catmull-Rom), Lanczos4
- **Seam fix** with configurable padding to eliminate the wrap-around discontinuity
- **Lanczos-windowed Sinc** (a=4, 64 taps/pixel) for high-quality reconstruction near the pole

## Installation

### Clone the repo

```bash
cd C:\dev
git clone https://github.com/bratgot/PolarTransform.git
```

Then copy or symlink `PolarTransform.nk` into your `.nuke` directory, or paste it directly into your Nuke script.

## Usage

1. Pipe your image into the PolarTransform node
2. Set **Operation** to *Rect To Polar (Unwrap)*
3. Apply your operations in polar space (e.g. horizontal blur = radial blur)
4. Use a second PolarTransform set to *Polar To Rect (Restore)* to convert back

## Requirements

- Nuke 13+ (BlinkScript support)
- GPU recommended for real-time performance

## Author

Created by MartyB
