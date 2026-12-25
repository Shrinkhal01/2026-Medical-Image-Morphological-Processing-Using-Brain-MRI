# Medical Image Morphological Processing Using Brain MRI

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Shrinkhal01/2026-Medical-Image-Morphological-Processing-Using-Brain-MRI/blob/main/Medical_Image_Morphological_Processing_Using_Brain_MRI.ipynb)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)](https://opencv.org/)

**[Try it in your browser](https://shrinkhal.in/projects/morphology-brain-mri.html)**: move the threshold and see each step change.

A clean, compact demonstration exploring classical mathematical morphology on 2D Brain Magnetic Resonance Imaging (MRI) scans.

---

## 📌 Project Overview & Aim

**Aim**: To demonstrate, analyze, and visually explain fundamental non-linear morphological image processing operations on 2D Brain MRI scans. The project explores how spatial neighborhood transformations—specifically **erosion, dilation, opening, closing, and boundary extraction**—modify the spatial geometry of anatomical regions without machine learning or clinical diagnostic models.

### 🔑 Key Characteristics
- **Strictly Classical Image Processing**: Zero Machine Learning, Deep Learning, CNNs, or statistical classifiers.
- **Concise**: Streamlined into **9 clear code cells + 11 concise Markdown cells**.
- **Image Loading**: Uses your 5 images from `Brain-MRI-Images/` if they exist. If not, it uses 5 slices of a free sample brain. You can press "Run all" in Colab without any files.
- **Worked Material**: Includes theoretical formulations, kernel heatmaps and multi-scale experiments.

---

## 🏗️ Morphological Processing Pipeline

```
Brain MRI Scan (Grayscale)
         │
         ▼
Spatial Representation & Statistics (μ, σ, Histogram)
         │
         ▼
Otsu Automatic Thresholding (Optimal Binarization)
         │
         ▼
Binary Image Mask (Foreground: Brain Tissue / Background: Void)
         │
 ┌───────┴──────────────────────────────┬──────────────────────────────┐
 │                                      │                              │
 ▼                                      ▼                              ▼
Morphological Erosion            Morphological Dilation       Structuring Elements
 (Shrinks Foreground)            (Expands Foreground)         (3x3, 5x5, 7x7 / Rect & Ellipse)
 │                                      │                              │
 ├──────────────────────────────────────┘                              │
 │                                                                     │
 ▼                                                                     ▼
Morphological Opening            Morphological Closing        Structuring Element Experiment
 (Erosion ➔ Dilation)            (Dilation ➔ Erosion)         (Kernel Scale & Shape Analysis)
 [Noise Elimination]              [Hole & Crack Filling]
 │                                      │
 └──────────────────┬───────────────────┘
                    │
                    ▼
      Morphological Boundary Extraction: β(A) = A - (A ⊖ B)
                    │
                    ▼
      Master Summary Visualization & 5-Slice Comparison
```

---

## 🔬 Mathematical Formulations

| Operation | Mathematical Set-Theoretic Definition | Primary Spatial / Geometric Effect |
| :--- | :--- | :--- |
| **Otsu Thresholding** | $g(x,y) = \mathbb{I}(f(x,y) \ge T^*)$ where $\sigma_B^2(T^*) = \max_T \sigma_B^2(T)$ | Separates brain parenchyma from background void. |
| **Erosion** | $A \ominus B = \{ z \in E \mid B_z \subseteq A \}$ | Shrinks foreground regions; strips outer pixel layer. |
| **Dilation** | $A \oplus B = \{ z \in E \mid (B^s)_z \cap A \neq \emptyset \}$ | Expands foreground regions; fills small dark gaps. |
| **Opening** | $A \circ B = (A \ominus B) \oplus B$ | Removes small spurs and noise without shrinking major structures. |
| **Closing** | $A \bullet B = (A \oplus B) \ominus B$ | Bridges fissures and fills interior dark holes. |
| **Internal Boundary** | $\beta(A) = A - (A \ominus B)$ | Extracts a clean 1-pixel-thick contour perimeter. |

---

## 📁 Repository Structure

```
.
├── Medical_Image_Morphological_Processing_Using_Brain_MRI.ipynb  # Google Colab notebook (20 cells)
├── Medical Image Morphological Processing-PPT_removed.pdf        # Slides (9 pages)
└── README.md                                                     # Project documentation
```

### Images used

- The pictures and numbers saved in the notebook come from 5 brain MRI images, `Neg0.jpg` to `Neg4.jpg`. These images are not in this repository.
- To use your own images, make a folder named `Brain-MRI-Images/` next to the notebook and put 5 `.jpg` or `.png` files in it. In Colab you can also set `DRIVE_FOLDER` to one folder in your Google Drive.
- If your folder has fewer than 5 images, the notebook tries the shared Google Drive folder of this project. If that also fails, it uses 5 slices of the MNI ICBM 2009a T1 brain template. It is an average of many MRI scans, not one patient. Your pictures and numbers will then be different from the saved ones.
- The sample comes inside the Python package `nilearn`. The notebook installs it when it is needed. This needs Python 3.10 or newer.
- Sample credit: Copyright (C) 1993-2004 Louis Collins, McConnell Brain Imaging Centre, Montreal Neurological Institute. Source and terms: [ICBM 152 Nonlinear atlases (2009)](https://nist.mni.mcgill.ca/?p=904).

---

## 🗣️ 10-Step Walkthrough

1. **Load Brain MRI**: Read a 2D brain MRI slice from `Brain-MRI-Images/`, or from the free sample.
2. **Matrix Representation**: Inspect spatial dimensions ($256 \times 256$) and intensity range $[0, 255]$.
3. **Statistical Characterization**: Compute mean ($\mu$), standard deviation ($\sigma$, contrast), and plot histogram.
4. **Binarization via Otsu**: Automatically separate brain tissue from background void without manual guessing.
5. **Kernel Design**: Construct $3\times3$, $5\times5$, and $7\times7$ rectangular and elliptical structuring elements.
6. **Erosion Transformation**: Shrink foreground to strip boundary pixels and eliminate thin spurs.
7. **Dilation Transformation**: Expand foreground to bridge small disconnected tissue gaps.
8. **Compound Filtering**: Apply opening for noise suppression and closing for internal hole sealing.
9. **Boundary Extraction**: Subtract eroded mask from binary mask to isolate clean 1-pixel anatomical boundaries and project them onto the original MRI in red.
10. **Validate Across Slices**: Run pipeline across all 5 images and compare kernel sizes.
