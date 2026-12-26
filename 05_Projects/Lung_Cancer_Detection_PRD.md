# PRD: Open-Source Lung Nodule Detection Assistant

**Working name:** NoduleAssist · **Status:** Draft v0.1 · 26 December 2026
**Research and education prototype. Not a medical device. Not for diagnosis or patient care.**
Targets and timeline are proposals to confirm.

## 1. Summary

Help a radiologist review a chest CT by proposing nodule locations, outlining them, measuring them, and giving an optional suspicion score. The radiologist makes every decision.

## 2. Background

The brief links [Concept to Clinic](https://concepttoclinic.drivendata.org/), a DrivenData open-source challenge run in 2017–2018 with the Addario Lung Cancer Foundation. Treat its [repository](https://github.com/concept-to-clinic/concept-to-clinic) as reference material, not a maintained base: expect outdated dependencies, and check its licence before reuse.

## 3. Users and goals

| User | Need |
|---|---|
| Radiologist (evaluator) | Fewer missed nodules, faster measurement |
| Researcher | Reproducible baseline |
| Developer | Open, testable components |

**Goals:** detection, segmentation, measurement, review interface, transparent evaluation.
**Non-goals:** autonomous diagnosis, treatment advice, X-ray input, hospital deployment.

## 4. ML framing

| Stage | Task | Output |
|---|---|---|
| 1 | 3D nodule detection | Candidate centres and scores |
| 2 | False-positive reduction | Refined scores |
| 3 | Segmentation | 3D mask, diameter, volume |
| 4 | Suspicion classification (research only) | Score with uncertainty |

**A nodule is not a cancer.** LIDC malignancy ratings are radiologists' impressions, not biopsy results. Label stage 4 "radiologist-rated suspicion", never "cancer probability".

## 5. Data

| Dataset | Detail |
|---|---|
| [LIDC-IDRI](https://pubmed.ncbi.nlm.nih.gov/21452728/) | 1,018 CT cases, two-phase annotation by four radiologists; CC BY 3.0 |
| [LUNA16](https://luna16.grand-challenge.org/Data/) | 888 scans with slice thickness ≤ 2.5 mm, taken from LIDC-IDRI; CC BY 4.0 |
| Independent external set | Needed for any generalisation claim; confirm access terms |

LUNA16 counts 1,186 reference nodules: at least 3 mm and accepted by at least 3 of 4 radiologists. Smaller and less-agreed findings are marked irrelevant and should not be penalised.

LUNA16 is derived from LIDC-IDRI, so **it is not an external test set**.

### Preprocessing
1. Read DICOM or MHD; verify spacing and orientation.
2. Convert to Hounsfield units.
3. Resample to 1 × 1 × 1 mm.
4. Clip to a lung window (about −1000 to 400 HU) and scale.
5. Segment lungs to limit the search space; check that wall-attached nodules are kept.
6. Sample 3D patches, balancing positives with hard negatives.

### Splits
Split **by patient**. Use LUNA16's 10 subsets for cross-validation. Keep scans of the same patient together.

## 6. Modelling

| Stage | Baseline | Stronger option |
|---|---|---|
| Candidates | Thresholding and morphology | 3D RetinaNet (MONAI) or nnDetection |
| False positives | Small 3D CNN | 3D ResNet, multi-scale |
| Segmentation | Region growing | 3D U-Net or nnU-Net |
| Suspicion | Size and density features | 3D CNN with calibrated outputs |

Use focal or Dice-based losses, 3D flips and rotations, mild intensity changes, and hard-negative mining. Start by reproducing a published baseline before designing anything new.

## 7. Evaluation

**Detection:** FROC, with sensitivity averaged at 1/8, 1/4, 1/2, 1, 2, 4 and 8 false positives per scan.

| Metric | Proposed target |
|---|---|
| Average FROC sensitivity, 10-fold | ≥ 0.80 |
| Sensitivity at 4 false positives per scan | ≥ 0.90 |
| Segmentation Dice | ≥ 0.75 |
| Diameter error | Mean ≤ 1.5 mm |
| Processing time per scan, one GPU | ≤ 5 minutes |

Break results down by nodule size, type (solid, part-solid, ground-glass), slice thickness, scanner maker, and patient age and sex where available. Review every missed large nodule.

**Reader study (only with ethics approval):** radiologists read with and without the tool; compare sensitivity, false calls and time.

## 8. System design

```mermaid
flowchart LR
    I[De-identified CT] --> V[Validate]
    V --> P[Preprocess]
    P --> D[Detect]
    D --> R[Reduce false positives]
    R --> S[Segment and measure]
    S --> W[Web viewer]
    W --> H[Radiologist accepts or rejects]
    H --> E[Export draft report]
```

**Stack:** Python, PyTorch, MONAI, SimpleITK, pydicom, FastAPI, OHIF or 3D Slicer, Docker.

## 9. Requirements

| ID | Requirement | Priority |
|---|---|---|
| F1 | Load a DICOM series | Must |
| F2 | List candidates sorted by score, jump to slice | Must |
| F3 | Show outline, diameter, volume | Must |
| F4 | Accept, reject or add a nodule | Must |
| F5 | Persistent "research only" warning | Must |
| F6 | Export CSV or a draft report | Should |
| F7 | Compare with a prior scan for growth | Could |

## 10. Safety, privacy and regulation

- Use only public, de-identified data unless ethics approval and data agreements exist.
- Never commit scans to the repository; check DICOM headers for identifiers.
- Encrypt stored data and keep audit logs.
- Clinical use would need regulatory clearance (for example CDSCO in India or FDA in the US), clinical validation and a quality system.
- Publish a model card listing populations and failure cases.

| Risk | Mitigation |
|---|---|
| Missed nodule trusted as normal | State that no finding does not mean no disease |
| Automation bias | Show uncertainty; allow reading before showing results |
| Scanner and population shift | External testing, input checks |
| Heavy compute | Patch training, mixed precision |

## 11. Testing

Unit tests for coordinate transforms and unit conversion, a known-scan regression test, malformed-DICOM handling, patient-leakage checks, and identifier scanning.

## 12. Milestones (12 weeks)

| Weeks | Work |
|---|---|
| 1–2 | Data, licences, preprocessing, visual checks |
| 3–4 | Detection baseline and FROC code |
| 5–6 | Improved detector, false-positive reduction |
| 7–8 | Segmentation and measurement |
| 9–10 | Viewer and API |
| 11–12 | Subgroup analysis, documentation, expert feedback |

## 13. Great ideas

- **Growth tracking** across visits.
- **Second-reader mode** that reveals findings after the human reads.
- **Uncertainty queue** for the hardest cases.
- **Similar-nodule search** with radiologist ratings.
- **3D Slicer plugin** so clinicians can test inside a familiar tool.

## 14. Done when

Cross-validated FROC is reproducible, limitations are documented, the viewer meets all "Must" items, and no claim of clinical readiness is made.

## 15. Implementation plan

### Flow of work
```text
licences → download → checksum → resample → verify annotations on slices
→ patient folds → detector → FP reduction → segmentation → calibration → viewer
```

### Coordinates
Annotations are in world millimetres. Convert with the scan origin, spacing and direction matrix, then draw each nodule on its slice to confirm before training.

### Training defaults
Patches of 96³ voxels, batch 4–8, AdamW or the framework's recommended optimiser, warm-up with cosine decay, mixed precision, early stopping on validation FROC.

### Experiment matrix
| ID | Experiment | Decision |
|---|---|---|
| E1 | Reproduce published baseline | Trustworthy pipeline |
| E2 | Patch size 64/96/128 | Context |
| E3 | With and without lung mask | Speed and missed wall nodules |
| E4 | Hard-negative mining rounds | False positives |
| E5 | With and without the second-stage classifier | Keep or drop |
| E6 | Internal vs. external data | Generalisation |

### API
`POST /studies` → `GET /studies/{id}/findings`

```json
{
  "model_version": "det-0.1",
  "disclaimer": "Research use only",
  "findings": [
    {"id": 1, "center_mm": [-42.5, 31.0, -118.0], "diameter_mm": 7.8,
     "volume_mm3": 248, "detection_score": 0.91}
  ]
}
```

### Repository
```text
noduleassist/
├── configs/   ├── data/ (git-ignored)
├── src/{dicom,preprocess,detect,segment,eval,serve}/
├── viewer/    ├── tests/     └── docs/ (model card, data card)
```

## Open questions

Is a radiologist advisor available? What GPU and storage? Is suspicion scoring wanted at all?
