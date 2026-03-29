# GCP Alignment Pipeline: Metric LiDAR–RGB Scene Reconstruction

A comprehensive pipeline for fusing LiDAR point clouds with RGB video frames, detecting visible reference objects (safety cones and silver plates) as Ground Control Points (GCPs), and aligning the reconstruction to achieve high absolute metric accuracy. Suitable for measurements, data fusion, and downstream modeling.

This pipeline takes raw LiDAR scans and video footage of a scene containing known reference objects, automatically detects those objects as GCPs, computes a precise similarity transformation, and produces a metric-accurate, colorized point cloud with full validation reports.

The approach combines classical photogrammetry techniques (GCP-constrained bundle adjustment, ICP registration) with computer vision (HSV color masking, reflectance thresholding) to provide robust, repeatable metric alignment. The pipeline handles missing input files gracefully and can run end-to-end on synthetic data for demonstration.

---

## Pipeline Steps

1. **Environment Setup & Imports** — Install and import all dependencies; define the global `CONFIG` dictionary with all tunable parameters.
2. **Prepare Inputs** — Load the LiDAR point cloud (PLY/LAS/E57), extract/load RGB video frames, and load the GCP reference table from CSV.
3. **Reference Object Detection** — Detect safety cones (orange, HSV masking) and silver survey plates (reflectance thresholding) in RGB frames using OpenCV.
4. **Coarse Alignment** — Pick corresponding 3D GCP pairs between LiDAR and world coordinates; solve a 7-DOF similarity transform (Umeyama algorithm) for scale, rotation, and translation.
5. **Fine ICP Registration + GCP-Constrained Refinement** — Apply point-to-plane ICP for fine alignment, then run `scipy.optimize.least_squares` with GCP constraints to minimise residuals.
6. **Apply Transform, Fuse & Colorize** — Apply the final transformation to the full-resolution LiDAR cloud, project RGB colors using camera poses, and optionally merge dense RGB clouds.
7. **Validate & Report** — Compute per-GCP RMSE, validate inter-GCP distances against known values, generate a 2×2 visualization dashboard, and print a formatted summary report.

---

## Installation

```bash
pip install -r requirements.txt
```

---

## Usage

### Prepare Your Inputs

| File | Description |
|------|-------------|
| `data/lidar_scan.ply` | LiDAR point cloud (PLY, LAS, or E57 format) |
| `data/frames/` | Directory of extracted video frames (`.jpg` or `.png`) |
| `data/sample_gcps.csv` | GCP reference table (see schema below) |

If real data files are not present, the notebook will automatically generate synthetic placeholders and run end-to-end for demonstration.

**Extract video frames (example):**
```bash
ffmpeg -i your_video.mp4 -vf "fps=2" data/frames/frame_%04d.jpg
```

### Run the Notebook

```bash
cd notebooks
jupyter lab gcp_alignment_pipeline.ipynb
```

Or open with JupyterLab:
```bash
jupyter lab
```

Navigate to `notebooks/gcp_alignment_pipeline.ipynb` and run all cells top-to-bottom (`Kernel → Restart & Run All`).

---

## Input Format

| File | Format | Notes |
|------|--------|-------|
| LiDAR point cloud | `.ply`, `.las`, `.e57` | Raw scan from LiDAR sensor or photogrammetry export |
| Video frames | `.jpg`, `.png` | Extracted at 2–5 fps; 20–100+ frames recommended |
| GCP CSV | `.csv` | See schema below |

---

## GCP CSV Schema

| Column | Type | Description |
|--------|------|-------------|
| `gcp_id` | string | Unique identifier (e.g., `Cone_1`, `Plate_A`) |
| `type` | string | `safety_cone` or `silver_plate` |
| `height_m` | float | Physical height in metres |
| `base_diameter_m` | float | Base diameter in metres |
| `world_X` | float | Known world X coordinate (metres) |
| `world_Y` | float | Known world Y coordinate (metres) |
| `world_Z` | float | Known world Z coordinate (metres) |
| `accuracy_m` | float | Survey accuracy in metres (e.g., `0.02` = ±2 cm) |
| `distance_to_next_m` | float | Distance to next GCP in metres (for validation) |
| `notes` | string | Free-text description |

---

## Output

All outputs are written to `data/output/`:

| File | Description |
|------|-------------|
| `lidar_aligned.ply` | Metric-aligned full-resolution LiDAR cloud |
| `lidar_aligned_colored.ply` | Colorized aligned cloud (RGB from video frames) |
| `alignment_report.png` | 2×2 visualization dashboard |

---

## Dependencies

| Library | Version | Purpose |
|---------|---------|---------|
| `numpy` | ≥1.24 | Numerical arrays and linear algebra |
| `pandas` | ≥2.0 | GCP table management and reporting |
| `matplotlib` | ≥3.7 | Visualization and reporting |
| `opencv-python` | ≥4.8 | Image processing, cone/plate detection |
| `open3d` | ≥0.18 | Point cloud I/O, ICP registration, visualization |
| `laspy` | ≥2.5 | LAS/LAZ point cloud file support |
| `scipy` | ≥1.11 | Similarity transform, least-squares optimization |
| `tqdm` | ≥4.65 | Progress bars |
| `Pillow` | ≥10.0 | Image I/O |
| `nbformat` | ≥5.9 | Notebook format support |
| `jupyterlab` | ≥4.0 | Notebook execution environment |

---

## Reference Objects

### Safety Cones (Orange)
Standard orange traffic cones are detected using HSV color masking in OpenCV. The apex of the cone serves as the GCP reference point. Typical dimensions: height 0.75 m, base diameter 0.40 m.

- **Detection method:** HSV masking (hue 5–25°, high saturation/value), morphological cleanup, contour analysis
- **Key point:** Apex (topmost point of the detected contour)
- **Expected accuracy:** ±2–5 cm with good lighting

### Silver Survey Plates
Reflective aluminium survey plates provide sub-centimetre accuracy due to their distinct high-reflectance signature. The center of the plate is used as the GCP reference point.

- **Detection method:** Grayscale threshold (≥200), aspect ratio filter (0.5–3.0), quadrilateral approximation
- **Key point:** Centroid of the detected rectangular region
- **Expected accuracy:** ±1–2 cm with clear visibility

---

## Accuracy Targets

| Metric | Target |
|--------|--------|
| GCP RMSE (well-surveyed) | ≤ 2 cm |
| GCP RMSE (tape-measured) | ≤ 5 cm |
| Distance validation error | ≤ 1% |
| ICP inlier RMSE | ≤ 3 cm |

---

## License

MIT License — see [LICENSE](LICENSE) for details.

