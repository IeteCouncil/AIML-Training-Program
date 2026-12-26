# PRD: Automated Tagging of Satellite Imagery

**Working name:** MapAssist · **Status:** Draft v0.1 · 26 December 2026
Targets and timeline are proposals to confirm.

## 1. Summary

Label every pixel of a satellite image with features such as buildings, roads and waterways, then export editable map polygons so people **correct** instead of draw.

## 2. Users and goals

| User | Need |
|---|---|
| GIS analyst | Draft layers to correct |
| Urban planner | Building and road coverage |
| Disaster response team | Fast base maps |

**Goals:** segmentation, GeoJSON export, a review interface, measured time saved.
**Non-goals:** military targeting, tracking people or individual vehicles over time, real-time video, navigation-grade accuracy.

## 3. ML framing

**Multi-label semantic segmentation:** classes can overlap, so each class gets its own sigmoid mask. Input is a multiband tile; output is one probability mask per class, converted to polygons.

## 4. Data: DSTL Kaggle dataset

[Competition page](https://www.kaggle.com/c/dstl-satellite-imagery-feature-detection)

- WorldView-3 scenes of 1 km × 1 km, in 3-band and 16-band versions; **25 images are labelled** for training.
- **10 classes:** buildings, miscellaneous man-made structures, roads, tracks, trees, crops, waterways, standing water, large vehicles, small vehicles.
- Bands: panchromatic (0.31 m), 8 multispectral (1.24 m), 8 SWIR (7.5 m).
- Labels are polygons in WKT format; GeoJSON versions are also provided.

**Before starting:** sign in to Kaggle, confirm the files can still be downloaded, and read the competition's data-use rules. They may limit use outside the competition or redistribution.

**Fallbacks or extensions:** SpaceNet (buildings and roads), and OpenStreetMap labels paired with openly licensed imagery.

### Preparation
1. Read imagery and convert WKT polygons to per-class masks using the provided grid sizes.
2. Register bands to a common grid; small offsets between sensors can exist.
3. Upsample SWIR, or feed it through a separate low-resolution branch.
4. Normalise each band using training statistics (robust percentiles).
5. Add indices: NDVI, NDWI, and others useful for vegetation and water.
6. Cut 256 × 256 tiles with overlap, oversampling tiles with rare classes.

### Splits
Split by **whole scene or spatial block**, never by random tile: neighbouring tiles would leak. With 25 scenes, use 5-fold grouped cross-validation and check each class appears in validation folds.

## 5. Modelling

| Stage | Model | Question |
|---|---|---|
| B0 | Spectral-index thresholds (water, vegetation) | How far does physics alone go? |
| B1 | Random forest on pixel features | Classical baseline |
| M1 | U-Net, RGB only | Deep baseline |
| M2 | U-Net, multispectral and indices | Do extra bands help? |
| M3 | U-Net++ or DeepLabv3+ with pretrained encoder | Better context |
| M4 | SegFormer | Is a transformer worth it on little data? |
| M5 | Per-class models or ensemble | Help rare classes |

**Loss:** binary cross-entropy plus Dice; try focal or Lovász for rare and thin classes.
**Augmentation:** flips, 90° rotations, scale, brightness and band jitter.
**Inference:** overlapping windows with blended edges and test-time augmentation.

### Post-processing
Per-class thresholds (from validation) → remove tiny blobs → morphological clean-up → vectorise → simplify polygons → square building corners → connect broken road segments.

## 6. Evaluation

| Metric | Use |
|---|---|
| Mean IoU (Jaccard) and per-class IoU | Primary |
| Precision, recall, F1 per class | Error type |
| Boundary F1 | Edge quality |
| Object-level F1 | Buildings found |
| Minutes to correct vs. draw | Product value |

**Proposed cross-validation targets:** buildings IoU ≥ 0.60, crops ≥ 0.70, trees ≥ 0.50, roads ≥ 0.50, mean over 10 classes ≥ 0.45, correction at least 50% faster than manual drawing. Vehicles and waterways may fall well short because examples are few; report them honestly.

## 7. System design

```mermaid
flowchart LR
    U[Upload GeoTIFF] --> T[Tiler]
    T --> M[Segmentation model]
    M --> S[Stitch and threshold]
    S --> V[Vectorise]
    V --> R[Review on web map]
    R --> E[Export GeoJSON]
    R --> F[Corrections store]
    F --> M
```

**Stack:** PyTorch, rasterio, GDAL, shapely, geopandas, FastAPI, Leaflet or MapLibre, QGIS for checking.

**API:** `POST /jobs` (image) → `GET /jobs/{id}` → `GET /jobs/{id}/features.geojson`. Preserve the coordinate reference system throughout.

## 8. Requirements

| ID | Requirement | Priority |
|---|---|---|
| F1 | Upload imagery and pick classes | Must |
| F2 | Overlay masks with adjustable opacity | Must |
| F3 | Export GeoJSON | Must |
| F4 | Accept, edit or delete polygons | Should |
| F5 | Highlight low-confidence areas for review | Should |
| F6 | Area statistics per class | Could |

A 1 km² scene should process in under 2 minutes on one GPU. Log model version per job.

## 9. Risks and ethics

| Risk | Mitigation |
|---|---|
| Very little labelled data | Pretraining, augmentation, self-supervised pretraining |
| One sensor, limited geography | Test on a different region; state limits |
| Class imbalance | Sampling and loss design |
| Dataset access or terms | Verify first; keep a fallback |
| Defence-origin data, surveillance misuse | Civilian use cases only; document intended use |

## 10. Milestones (8 weeks)

1. Access, exploration, mask generation
2. Splits, B0, B1
3. M1
4. M2 and band ablation
5. M3 and M4
6. Post-processing and vectorisation
7. Web review tool
8. Time-saved study and report

## 11. Great ideas

- **Active learning:** send the most uncertain tiles to annotators first.
- **Change detection** between two dates (needs a second, time-series source).
- **OpenStreetMap gap finder:** flag buildings and roads that are missing.
- **Click-to-segment** editing with a promptable segmentation model.
- **Flood view** comparing water masks before and after an event.

## 12. Done when

Grouped-CV results per class are published, export opens correctly in QGIS, and the time-saved test is complete.

## 13. Implementation plan

### Flow of work
```text
access check → rasterise labels → visual QA → grouped folds → tiles
→ baselines → U-Net → band ablation → stronger encoders → vectorise → review tool
```

### Converting coordinates
DSTL polygons use image-specific coordinates. Scale them to pixels with the supplied `x_max` and `y_min` per image, then overlay every mask on its image and inspect it. An error here silently ruins training.

### Training defaults
AdamW, learning rate 3e-4, cosine schedule, batch 16, 256 × 256 tiles, up to 80 epochs, early stopping on mean IoU, mixed precision.

### Experiment matrix
| ID | Experiment | Decision |
|---|---|---|
| E1 | RGB vs. RGB+NIR vs. multispectral vs. all bands | Input channels |
| E2 | BCE, Dice, focal, Lovász | Loss |
| E3 | Tile 128/256/512 | Context |
| E4 | Uniform vs. class-balanced sampling | Rare classes |
| E5 | One multi-label model vs. per-class models | Architecture |
| E6 | With and without test-time augmentation | Speed trade-off |

### Error analysis
Look for shadows read as water, dry riverbeds read as roads, tree cover hiding tracks, and bright roofs merged together. Keep a gallery of the worst 20 tiles per class.

### Repository
```text
mapassist/
├── configs/   ├── data/ (git-ignored)
├── src/{ingest,tiling,models,postprocess,eval,serve}/
├── web/       ├── tests/     └── reports/
```

### Tests
Polygon to mask to polygon keeps area within tolerance; stitched output matches scene size; exported coordinates are correct; no scene spans two folds; empty tiles produce no features.

### Monitoring
Track correction rate per class and input band statistics. A rising correction rate signals a new geography, season or sensor.

## Open questions

GPU and deadline? Which classes matter most? Is there a local area (for example, around Mumbai) with legally usable imagery for a test?
