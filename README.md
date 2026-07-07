# Identity-Preserving Synthetic Dermoscopic Lesion Generation via ABCD Prompting

This repository contains **synthetic (AI-generated) skin mole / lesion images** for paper: Identity-Preserving Synthetic Dermoscopic Lesion Generation via ABCD Prompting. All the data are tested and resulted in Human review section of paper.

Each generated image was produced from a corresponding real image in the
[ISIC (International Skin Imaging Collaboration)](https://www.isic-archive.com/)
archive. The original ISIC images are **not redistributed here** — only the
synthetic outputs and the metadata linking them back to their ISIC source IDs
are provided.

## Contents

```
molegenerator/
├── assests/
│   └── data/                # 100 generated (synthetic) images
│       ├── synthetic_ISIC_0000099.png
│       ├── synthetic_ISIC_0000107.png
│       └── ...
├── metadata.csv             # mapping + generation prompt
└── README.md
```

- `assests/data/` — 100 synthetic images sampled from the corresponding
ISIC images. Every generated file uses the prefix `synthetic_` so it can
never be confused with a real image.
- `metadata.csv` — one row per generated image.



## `metadata.csv` columns


| Column                | Description                                                                |
| --------------------- | -------------------------------------------------------------------------- |
| `original_file_name`  | File name of the source image in the ISIC archive (reference only).        |
| `generated_file_name` | File name of the synthetic image in `assests/data/` (`synthetic_` prefix). |
| `prompt`              | ABCD (XAI) analysis of the lesion, formatted as four `A/B/C/D` lines.      |




## Samples

First 3 rows of `metadata.csv`, with the actual generated image inlined.


| Generated image | `generated_file_name`                  | `prompt`                                                                                                                                                                                                                                                                                                                     |
| --------------- | ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <img src="assests/data/synthetic_ISIC_0000099.png" width="150"> | `synthetic_ISIC_0000099.png` (`assests/data/synthetic_ISIC_0000099.png`) | A: Asymmetry — the lesion is symmetric in shape and symmetric in color distribution. B: Border — 4 concave part(s) on the outline; the lesion fills 0.979 of its convex hull. C: Color — 4 color(s) detected: dark brown, light brown, red, orange. D: Diameter — bounding box 289.7 x 266.4 px (no ruler scale available).  |
| <img src="assests/data/synthetic_ISIC_0000107.png" width="150"> | `synthetic_ISIC_0000107.png` (`assests/data/synthetic_ISIC_0000107.png`) | A: Asymmetry — the lesion is asymmetric in shape and asymmetric in color distribution. B: Border — 11 concave part(s) on the outline; the lesion fills 0.784 of its convex hull. C: Color — 2 color(s) detected: dark brown, light brown. D: Diameter — bounding box 315.2 x 460.8 px (no ruler scale available).            |
| <img src="assests/data/synthetic_ISIC_0000115.png" width="150"> | `synthetic_ISIC_0000115.png` (`assests/data/synthetic_ISIC_0000115.png`) | A: Asymmetry — the lesion is symmetric in shape and asymmetric in color distribution. B: Border — 4 concave part(s) on the outline; the lesion fills 0.950 of its convex hull. C: Color — 3 color(s) detected: dark brown, light brown, orange. D: Diameter — bounding box 333.7 x 146.2 px (no ruler scale available). |



## Important notes

- **No real images are stored in this repository.** The `original_file_name`
column is a reference to the ISIC archive only; download the originals from
ISIC directly if you need them.
- All images under `assests/data/` are **synthetic** and intended for research,
data augmentation, and experimentation — **not** for clinical use or diagnosis.
- The `synthetic_` prefix identifies every file in this repository as generated
data.

