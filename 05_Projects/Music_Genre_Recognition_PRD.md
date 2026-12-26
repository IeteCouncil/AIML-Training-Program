# PRD: Music Genre Recognition Using Neural Networks

**Status:** Draft v0.1 · 26 December 2026
**Working name:** GenreLens
**Note:** targets, timeline and scope choices are proposals to confirm.

---

## Contents

1. Summary
2. Problem, users and scope
3. ML problem framing
4. Datasets
5. Data pipeline
6. Features
7. Models
8. Training and experiment plan
9. Evaluation
10. Product requirements
11. System design
12. Repository and reproducibility
13. Testing
14. Monitoring and retraining
15. Risks and ethics
16. Milestones
17. Great ideas (stretch)
18. Definition of done
19. Assumptions and open questions

---

## 1. Summary

GenreLens takes an audio clip and predicts its musical genre, with a confidence for each class and a timeline showing how the prediction changes through the song.

The central question is:

> **How well can a model recognise genre in music by artists it has never heard?**

A model can score well by recognising an artist, album or recording quality instead of genre. This project treats honest evaluation as a feature, not an afterthought.

## 2. Problem, users and scope

### 2.1 Problem

Large music collections need genre labels for search, browsing and playlists. Manual tagging is slow and inconsistent. Genre is also subjective, so a useful system shows uncertainty instead of one hard answer.

### 2.2 Users

| User | Job to be done | Value |
|---|---|---|
| Listener | "What genre is this track?" | Instant answer with alternatives |
| Independent artist | Tag an upload before publishing | Suggested tags |
| Library or app owner | Organise many files | Batch tagging |
| Student or researcher | Compare audio models fairly | Reproducible benchmark |

### 2.3 Goals

- Classify clips into a fixed set of genres.
- Compare classical ML, CNNs, a CRNN and pretrained audio models on identical splits.
- Ship a demo that explains its predictions.
- Publish a reproducible report, including failures.

### 2.4 Non-goals (v1)

- Song identification (fingerprinting)
- Recommendation or music generation
- Mood, instrument or lyric analysis
- Fine-grained subgenres
- Live streaming classification
- Commercial deployment

## 3. ML problem framing

| Item | Choice |
|---|---|
| Task | Single-label, multi-class classification |
| Input | Audio clip, any common format, at least 3 s |
| Model input | Log-mel spectrogram (or waveform for some pretrained models) |
| Output | Probability per genre |
| Unit of training | 3 s segment (custom models); the model's native window (pretrained) |
| Unit of evaluation | **Whole track**, by averaging segment probabilities |
| Loss | Cross-entropy with label smoothing 0.05 |
| Primary metric | Macro-F1 at track level |

**Why a neural network?** Genre depends on timbre, rhythm and harmony patterns that are hard to hand-design. Classical models still serve as the bar a network must clear.

**Later extension:** many songs belong to several genres, so v2 can move to multi-label prediction (sigmoid outputs) using FMA's genre hierarchy.

## 4. Datasets

### 4.1 Comparison

| | GTZAN | FMA small | FMA medium |
|---|---|---|---|
| Clips | 1,000 × 30 s | 8,000 × 30 s | 25,000 × 30 s |
| Genres | 10, balanced | 8, balanced | 16, unbalanced |
| Download | Small | 7.2 GiB | 22 GiB |
| Role | Prototype and literature comparison | **Primary benchmark** | Scale and imbalance study |

- **GTZAN genres:** blues, classical, country, disco, hip-hop, jazz, metal, pop, reggae, rock.
- **FMA small genres:** Electronic, Experimental, Folk, Hip-Hop, Instrumental, International, Pop, Rock.

FMA also provides `fma_metadata.zip` (342 MiB) with `tracks.csv`, `genres.csv` and precomputed librosa features in `features.csv`, plus a proposed train/validation/test split.

### 4.2 Known data problems

**GTZAN** has repeated clips, repeated artists, wrong labels and distorted files ([Sturm, 2013](https://arxiv.org/abs/1306.1461)). Required actions:

- Remove exact repeats and listed distorted files.
- Group clips by artist using Sturm's index, so one artist never spans two splits.
- Report results under both a random split and the artist-filtered split. The gap shows how much the random split inflates the score.
- Clips with unidentified artists go into training only.

**FMA** has known errata (see the [repository](https://github.com/mdeff/fma) wiki). Some files may be short or unreadable.

- Validate every file on load; log and exclude failures.
- Publish the excluded track IDs.

### 4.3 Splits

- **FMA:** use the official split in `tracks.csv`. Assert in code that no artist ID appears in two splits.
- **GTZAN:** artist-grouped 5-fold cross-validation.
- **Test sets are used once** per final model.
- Split by track **before** cutting segments. Cutting first leaks near-identical audio into the test set.

### 4.4 Licences

FMA audio is Creative Commons licensed, with terms that vary by track. Check the licence field before redistributing any clip. Do not ship GTZAN audio in the repository or demo.

## 5. Data pipeline

```mermaid
flowchart LR
    A[Raw audio] --> B[Validate]
    B --> C[Mono and resample]
    C --> D[Split by track and artist]
    D --> E[Segment]
    E --> F[Log-mel]
    F --> G[Cache]
    G --> H[Augment, train only]
    H --> I[Model]
    I --> J[Average per track]
```

1. **Validate:** decodes, duration at least 3 s, not silent.
2. **Standardise:** mono, 22,050 Hz (resample again if a pretrained model needs another rate).
3. **Split:** assign each track to a split.
4. **Segment:** 3 s windows with 50% overlap, about 19 per 30 s clip. FMA small's training portion then gives roughly 120,000 segments.
5. **Transform:** log-mel spectrogram.
6. **Cache:** `float16` arrays. All of FMA small at 128 mels is about 2.5 GiB.
7. **Normalise:** mean and standard deviation from the **training set only**.

## 6. Features

### 6.1 Log-mel (primary)

| Parameter | Value |
|---|---|
| Sample rate | 22,050 Hz |
| FFT size | 2048 |
| Hop length | 512 |
| Mel bands | 128 |
| Frames per 3 s | about 130 |

```python
import librosa
import numpy as np

def log_mel(path, sr=22050, n_mels=128):
    y, _ = librosa.load(path, sr=sr, mono=True)
    mel = librosa.feature.melspectrogram(
        y=y, sr=sr, n_fft=2048, hop_length=512, n_mels=n_mels
    )
    return librosa.power_to_db(mel, ref=np.max).astype(np.float16)
```

### 6.2 Hand-crafted (baselines)

Mean and variance over time of: 20 MFCCs and their deltas, chroma, spectral centroid, bandwidth, contrast and roll-off, zero-crossing rate, RMS energy, and tempo.

### 6.3 Ablations

| Question | Variants |
|---|---|
| Which representation? | log-mel, MFCC, CQT, chroma |
| How much resolution? | 64, 96, 128 mels |
| How much context? | 3, 5, 10 s segments |
| Does rhythm help? | log-mel alone vs. with a tempogram channel |
| Harmonic or percussive? | full mix vs. HPSS two-channel input |

## 7. Models

Build in this order. Each stage must justify its extra cost.

### M0: Sanity floor
Majority class (12.5% accuracy on balanced FMA small, 10% on GTZAN).

### M1: Classical baselines
Logistic regression, SVM (RBF) and LightGBM on hand-crafted features.

### M2: Small CNN from scratch

```text
Input (1 × 128 × 130)
→ [Conv 3×3, BatchNorm, ReLU, MaxPool 2×2] × 4   channels: 32, 64, 128, 256
→ Global average + max pooling
→ Dropout 0.3
→ Linear → number of genres
```

### M3: CRNN
CNN blocks that pool mostly along frequency, then a bidirectional GRU (128 units) and attention pooling over time. Tests whether temporal structure matters.

### M4: Transfer learning (expected best)

| Candidate | Why try it |
|---|---|
| PANNs CNN14 | CNN pretrained on AudioSet |
| Audio Spectrogram Transformer | Attention over spectrogram patches |
| BYOL-A | Self-supervised audio embeddings |

Train in three steps: frozen embeddings with a linear head, then unfreeze the top blocks, then fine-tune all layers at a low learning rate. Use each model's own preprocessing (sample rate, mel settings, window length).

**Reference points from the literature** (protocols differ, so they are context, not targets):

- [PANNs paper](https://arxiv.org/pdf/1912.10211), GTZAN: CNN14 scored 0.758 from scratch and 0.915 fine-tuned.
- [Rai and Bhattacharjee, 2026](https://arxiv.org/abs/2603.13871): BYOL-A embeddings reached 81.5% on GTZAN and 64.3% on FMA small.

### M5: Ensemble (optional)
Average the probabilities of the best CNN-based and best transformer model. Keep it only if macro-F1 rises by at least 0.02.

## 8. Training and experiment plan

### 8.1 Default settings

| Setting | Value |
|---|---|
| Optimiser | AdamW |
| Learning rate | 1e-3 (scratch); 1e-4 head and 1e-5 backbone (fine-tune) |
| Schedule | Cosine with warm-up |
| Batch size | 32–64 |
| Epochs | Up to 60, early stopping on validation macro-F1 (patience 8) |
| Precision | Mixed |
| Seeds | 3 per final configuration |

### 8.2 Augmentation (training only)

- SpecAugment (time and frequency masks)
- Mixup (alpha 0.2–0.4)
- Random gain and time shift
- Background noise
- Mild time stretch (±10%)
- Pitch shift (±2 semitones), tested separately because it may affect genre cues

### 8.3 Experiment matrix

| ID | Experiment | Data | Decision it informs |
|---|---|---|---|
| E1 | M1 baselines | GTZAN, FMA small | Bar to beat |
| E2 | Random vs. artist-filtered split | GTZAN | Size of leakage |
| E3 | M2 with no augmentation | FMA small | CNN reference |
| E4 | Add augmentations one at a time | FMA small | Which to keep |
| E5 | Feature ablations | FMA small | Final input |
| E6 | M3 vs. M2 | FMA small | Value of temporal modelling |
| E7 | M4: frozen, partial, full | FMA small | Fine-tuning depth |
| E8 | Best model | FMA medium | Imbalance behaviour |
| E9 | Cross-dataset test on shared genres | GTZAN ↔ FMA | Real generalisation |

Change one thing at a time. Select on validation data only. Log every run.

## 9. Evaluation

### 9.1 Metrics

- **Macro-F1** (primary), accuracy, top-2 accuracy
- Per-genre precision and recall
- Confusion matrix
- Expected calibration error, before and after temperature scaling
- Latency and model size

### 9.2 Proposed targets (track level, artist-independent)

| Stage | FMA small accuracy | GTZAN accuracy |
|---|---|---|
| M1 classical | ≥ 0.45 | ≥ 0.55 |
| M2/M3 from scratch | ≥ 0.50 | ≥ 0.65 |
| M4 pretrained | ≥ 0.60 | ≥ 0.75 |

Revisit these after E1. Report mean ± standard deviation across seeds or folds.

### 9.3 Error analysis

- Listen to the 30 most confident mistakes; mark each as model error, label error or genuinely ambiguous.
- Study confused pairs (likely candidates: rock and pop, experimental and instrumental).
- Compare the first, middle and last third of tracks.
- Test robustness to noise, low-bitrate MP3 and volume change.

### 9.4 Explainability

Use Grad-CAM on CNN models to highlight the time and frequency regions behind a prediction. Check that the highlights do not rest on silence, edges or compression artefacts.

## 10. Product requirements

| ID | Requirement | Priority |
|---|---|---|
| F1 | Upload WAV, MP3, FLAC or OGG | Must |
| F2 | Show top 3 genres with probabilities | Must |
| F3 | Show "uncertain" below a validated confidence threshold | Must |
| F4 | Show the spectrogram | Must |
| F5 | Show a genre timeline across the track | Should |
| F6 | Grad-CAM overlay | Should |
| F7 | Batch classify a folder to CSV | Should |
| F8 | Record from the microphone | Could |
| F9 | "This is wrong" feedback | Could |

**Demo flow:** upload → progress → top genre and alternatives → spectrogram and timeline → optional explanation.

| Non-functional | Target |
|---|---|
| Latency | Under 5 s for a 30 s clip on CPU |
| Upload limit | 20 MB or 10 minutes |
| Privacy | Delete uploads after inference unless the user opts in |
| Errors | Clear message for corrupt, silent or too-short audio |

**Caveat shown in the UI:** the model only knows its training genres and will force other styles, including many regional ones, into them.

## 11. System design

```mermaid
flowchart TB
    U[Web demo: Gradio or Streamlit] --> API[FastAPI]
    API --> V[Validate upload]
    V --> P[Shared preprocessing]
    P --> M[Model: PyTorch or ONNX]
    M --> A[Aggregate and calibrate]
    A --> U
    T[Training pipeline] --> R[Model registry]
    R --> M
    T --> L[Experiment tracker]
```

Training and serving **must import the same preprocessing module** to avoid skew.

### API

`POST /v1/predict` (multipart audio file)

```json
{
  "model_version": "cnn14-fma-v1",
  "duration_s": 30.0,
  "top_genres": [
    {"genre": "Hip-Hop", "probability": 0.71},
    {"genre": "Electronic", "probability": 0.17},
    {"genre": "Pop", "probability": 0.06}
  ],
  "uncertain": false,
  "timeline": [{"start_s": 0.0, "end_s": 3.0, "genre": "Hip-Hop"}]
}
```

Other endpoints: `GET /health`, `GET /v1/genres`.

### Suggested stack

Python, librosa, PyTorch, torchaudio, scikit-learn, LightGBM, Weights & Biases or MLflow, FastAPI, Gradio, ONNX Runtime, Docker. Pin versions; older dataset code may not run on current releases.

## 12. Repository and reproducibility

```text
music-genre-recognition/
├── README.md
├── PRD.md
├── requirements.txt
├── configs/            # one YAML per experiment
├── data/               # git-ignored
│   └── splits/         # committed split files
├── src/
│   ├── data/           # download, validate, split
│   ├── features/       # shared preprocessing
│   ├── models/
│   ├── train.py
│   ├── evaluate.py
│   └── serve/
├── notebooks/          # exploration only
├── tests/
└── reports/            # figures, model card, data card
```

Example config:

```yaml
experiment: e3_cnn_fma_small
seed: 42
data: {dataset: fma_small, segment_s: 3.0, overlap: 0.5}
features: {type: logmel, sr: 22050, n_mels: 128, hop: 512}
model: {name: small_cnn, dropout: 0.3}
train: {epochs: 60, batch_size: 64, lr: 0.001, patience: 8}
```

## 13. Testing

| Test | Checks |
|---|---|
| Split integrity | No track or artist shared across splits |
| Feature shape | Fixed input gives the expected tensor shape |
| Train/serve parity | Same file gives identical features in both paths |
| Overfit one batch | Training loop and labels work |
| Label shuffle | Accuracy falls to chance, otherwise there is leakage |
| Bad input | Silent, corrupt and short files fail cleanly |
| Export parity | ONNX output matches PyTorch within tolerance |

## 14. Monitoring and retraining

- Log model version, latency, confidence and predicted genre; never log audio by default.
- Watch for shifts in predicted-genre mix, rising "uncertain" rates and loudness or duration drift.
- Review opted-in feedback before adding it to training data.
- Retrain only when a candidate beats the current model on the frozen test set and on new data.
- Keep the previous model for rollback.

## 15. Risks and ethics

| Risk | Impact | Mitigation |
|---|---|---|
| Artist or album leakage | Inflated scores | Grouped splits and automated test |
| Noisy, subjective labels | Capped performance | Top-2 metric, manual error review |
| Small GTZAN dataset | Overfitting | Transfer learning, augmentation, cross-validation |
| Western-centric genre set | Poor on Indian and other regional music | State the limit; collect a licensed test set in v2 |
| Vague labels such as "International" | Confusion | Report per genre; do not over-interpret |
| Limited GPU | Delays | Cache features, start with frozen embeddings |
| Copyrighted uploads | Legal exposure | Do not retain or redistribute audio |

Publish a **model card** (intended use, limits, per-genre results) and a **data card** (sources, licences, exclusions).

## 16. Milestones

Assumes 1–3 people, part-time, with access to one GPU such as a free notebook service.

| Week | Work | Exit criterion |
|---|---|---|
| 1 | Download, validate, explore | Data report and frozen splits |
| 2 | Features and M1 | Baseline table |
| 3 | M2 and augmentation | CNN beats M1, or the reason is documented |
| 4 | Ablations and M3 | Input and architecture chosen |
| 5–6 | M4 fine-tuning | Best model selected on validation |
| 7 | Final test, error analysis, calibration | Results report |
| 8 | API, demo, documentation | Working demo and model card |

**Minimum version if time is short:** GTZAN and FMA small, M1, M2, a frozen pretrained model and a Gradio demo.

## 17. Great ideas (stretch)

1. **Genre DNA:** show a song as a blend, for example mostly folk with some pop.
2. **Genre timeline:** colour the waveform by predicted genre to find style changes.
3. **Sounds-like search:** use embeddings to return the closest tracks.
4. **Genre map:** a 2D UMAP plot of embeddings, clickable to play licensed clips.
5. **Hear the evidence:** play back the region Grad-CAM highlights.
6. **Indian music extension:** add licensed Hindustani, Carnatic, folk and film music with artist-independent splits.
7. **Stem ablation:** remove drums or vocals and measure how predictions change.
8. **Hierarchical prediction:** parent genre first, then subgenre.
9. **On-device model:** distil the best model into a small CNN.

## 18. Definition of done

- A fresh clone can rebuild features, train and evaluate using documented commands.
- M1, M2 and at least one pretrained model are compared on identical splits.
- Leakage tests pass.
- Targets are met, or the gap is explained with evidence.
- The demo meets all "Must" requirements.
- The report, model card and data card are complete.

## 19. Assumptions and open questions

**Assumed:** an academic or portfolio project, PyTorch, non-commercial use.

1. What is the deadline and team size?
2. What GPU is available?
3. Is Indian music in scope for v1?
4. Is the goal a research comparison, a polished demo or both?

## References

- [FMA repository](https://github.com/mdeff/fma) and [paper](https://arxiv.org/abs/1612.01840)
- [Sturm: GTZAN contents and faults](https://arxiv.org/abs/1306.1461)
- [PANNs paper](https://arxiv.org/abs/1912.10211)
- [Pretrained audio representations for genre classification](https://arxiv.org/abs/2603.13871)
- [gtzan.keras](https://github.com/Hguimaraes/gtzan.keras) (linked in the brief; its code and results were not reviewed)
- [librosa documentation](https://librosa.org/doc/latest/index.html)
