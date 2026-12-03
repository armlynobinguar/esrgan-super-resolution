# Super Resolution with ESRGAN

A Google Colab script that upscales images 4x with a pre-trained ESRGAN model from TensorFlow Hub and compares the result against bicubic upscaling.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

## About

A short study of single-image super resolution. The script loads the `captain-pool/esrgan-tf2` model from TensorFlow Hub, runs it on a sample image, then measures quality on a satellite photo by downscaling it 4x with bicubic interpolation, upscaling it again with ESRGAN and computing PSNR against the original.

## Repository at a glance

| | |
|---|---|
| Created | January 1, 2022 |
| Last commit | January 1, 2022 |
| Commits | 2 |
| Main language | Python |
| License | MIT |
| Status | Archived learning project, no longer maintained |

## What's inside

| File | What it does |
|---|---|
| `image_super_resolution_using_esrgan.py` | Colab notebook exported as a Python script: image preprocessing, ESRGAN inference, timing, PSNR evaluation and a side-by-side plot of the original, the 4x bicubic version and the super-resolution output. |
| `LICENSE` | MIT License. |

## How it works

- `preprocess_image` loads an image, drops the alpha channel and crops it so each side is divisible by 4
- The ESRGAN model (`https://tfhub.dev/captain-pool/esrgan-tf2/1`) is loaded with `tensorflow_hub` and applied to the image
- `downscale_image` makes a low-resolution copy with bicubic resampling (Pillow)
- Quality is measured with `tf.image.psnr`, and the images are plotted with Matplotlib

## Getting started

The script is a Colab export: it contains shell commands (`!wget`) and mounts Google Drive, so it is meant to be pasted into a Colab notebook rather than run as a plain Python file. It needs `tensorflow`, `tensorflow_hub`, `Pillow`, `numpy` and `matplotlib`, and downloads its sample images from the web. One `print` statement in the evaluation section is missing a closing parenthesis and needs fixing before that cell will run.

## Commit history

- **January 1, 2022**: repository created and the script uploaded (2 commits).

## Author

Armielyn Obinguar ([@armlynobinguar](https://github.com/armlynobinguar))
