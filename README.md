# Droplet Image Decoding Software

A Python pipeline for segmenting droplets from fluorescence images, classifying them by color (dye combination), and detecting fluorescence (blink) signals. Designed for 200-column × 50-row microdroplet arrays.

## Dependencies

- Python 3.7 or higher
- Required packages:

matplotlib==3.4.3
numpy==1.20.3
opencv-python==4.5.3.56
openpyxl==3.0.10
scikit-learn==1.1.1

## File Structure

- `DropletSeparator.py` – droplet segmentation (adaptive threshold + contour detection + column alignment)
- `DropletClassifier.py` – color classification using RGB histogram + Gaussian Mixture Model clustering
- `BlinkDetector.py` – fluorescence (blink) detection via HSV V‑channel thresholding
- `FileProcessor.py` – Excel read/write (record.xlsx)
- `run.py` – batch processing for multiple chips
- `test.py` – single‑chip debugging

## Quick Start

Use `test.py`:

1. Place your images (`A.jpg`, `B.jpg`, `red.jpg`, `green.jpg`, `blue.jpg`, `D.jpg`, `E.jpg`) in `src2/`.
2. Put `test.py` in the parent folder.
3. Run: python test.py

Results are saved in `det/`. Edit paths in `test.py` if your images are elsewhere.

## Input Images

- `A.jpg` – main image for segmentation and color classification
- `B.jpg` – reference image for color classification
- `red.jpg` – red channel separation image
- `green.jpg` – green channel separation image
- `blue.jpg` – blue channel separation image
- `D.jpg` – second image for segmentation (e.g., fluorescence background)
- `E.jpg` – image for fluorescence (blink) detection

## Output

- `record.xlsx` – contains droplet coordinates, color class, blink status, and summary counts
- Annotated images (bounding boxes) and cropped droplet thumbnails (optional)

## Key Parameters

- `block_size`, `C` – adaptive threshold parameters (tune for contrast)
- `area_list` – [min, max] droplet area in pixels
- `value` – V‑channel threshold for blink detection (lower = more sensitive)

## Citation

If you use this software, please cite our paper: [Fluorescence Encoding-enabled Multiplexed Droplet Digital RPA-CRISPR/Cas12a Assay for Rapid Screening of Bacterial Pathogens Responsible for Lower Respiratory Tract Infections]