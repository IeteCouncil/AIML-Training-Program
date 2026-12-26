# PRD: Music and Audio Recommendation System

**Working name:** SoundAlike · **Status:** Draft v0.1 · 26 December 2026
Targets and timeline are proposals to confirm.

## 1. Summary

Given a song, return songs that are similar and say why: **sound**, **lyrics**, or **what listeners play together**. The research question:

> Can content (audio and lyrics) predict similarity well enough to recommend songs that have no listening history?

## 2. Users and goals

| User | Need |
|---|---|
| Listener | "More like this" |
| New artist | Be discoverable with zero plays |
| Curator | Build a coherent playlist from seed songs |

**Goals:** similar-song search; personalised top-N; cold-start support; a short explanation per result.
**Non-goals (v1):** streaming or hosting audio, real-time session modelling, social features, commercial use.

## 3. What "similar" means

There is no single ground truth, so define three and report them separately.

| Signal | Proxy label | Source |
|---|---|---|
| Listening | Songs co-played by the same users | Taste Profile |
| Social | Similar-track and tag data | Last.fm dataset |
| Cover versions | Same composition | SecondHandSongs |

## 4. ML framing

| Task | Type | Output |
|---|---|---|
| Item similarity | Metric learning / retrieval | Embedding per song |
| Personalised recommendation | Ranking with implicit feedback | Top-N list |
| Cold start | Regression from content to collaborative embedding | Vector for an unplayed song |

## 5. Data

The brief's `labrosa.ee.columbia.edu` link is old; the project site is [millionsongdataset.com](http://millionsongdataset.com/).

| Dataset | Contents | Role |
|---|---|---|
| MSD 10,000-song subset (1%, 1.8 GB) | Metadata and derived audio features | Build the pipeline |
| Full MSD | 1 million songs | Scale-up |
| [musiXmatch](http://millionsongdataset.com/musixmatch/) | Lyrics as bag-of-words over the top 5,000 words | Lyric similarity |
| Echo Nest Taste Profile | Play counts, about 1 million users | Collaborative signal |
| Last.fm, SecondHandSongs | Tags, similar tracks, covers | Evaluation |

### Constraints that shape the design

1. **MSD has no audio**, only derived features (per-segment timbre and chroma, tempo, loudness, key). Do not depend on fetching preview clips from third parties.
2. **Lyrics are word counts, not text.** Word order is lost, so sentence-level language models are not appropriate on this data.
3. **The 1% subset overlaps thinly** with Taste Profile and lyrics. Measure the overlap on day one. Use it for code, not conclusions.
4. **Raw-audio demo:** use a Creative Commons source such as [FMA](https://github.com/mdeff/fma). It is a separate track; its results are not comparable with MSD results.

### Preparation
- Join on MSD track and song IDs; apply the published mismatch list.
- Summarise variable-length segments (mean, variance, covariance, percentiles) or keep fixed-length sequences.
- TF-IDF for lyrics; detect and separate non-English songs.
- Convert play counts to confidence weights: `1 + α·log(1 + plays)`.
- Filter users and songs with very few interactions; report what was removed.

### Splits
- **Warm start:** hold out 20% of each user's interactions.
- **Cold start:** hold out whole songs, grouped by artist.
- Fit scalers and vocabularies on training data only.

## 6. Modelling ladder

| Stage | Model | Purpose |
|---|---|---|
| R0 | Most popular | Floor |
| R1 | Item co-occurrence / item kNN | Simple collaborative baseline |
| R2 | Implicit ALS matrix factorisation, BPR | Strong collaborative baseline |
| C1 | Cosine similarity on audio summaries | Audio-only |
| C2 | Cosine similarity on lyric TF-IDF | Lyrics-only |
| C3 | Siamese network with triplet loss on segment sequences (1D CNN) | Learned audio similarity |
| C4 | Content to ALS-vector regression | Cold start |
| H1 | Two-tower model: user tower and song tower (audio, lyrics, metadata) | Hybrid retrieval |
| H2 | Gradient-boosted re-ranker over candidates | Final ordering |

**Triplets:** anchor, a co-listened or same-cover positive, and a negative sampled by popularity. Add hard negatives after the loss stabilises.

## 7. Architecture

```mermaid
flowchart LR
    A[Audio features] --> E[Song encoder]
    L[Lyrics] --> E
    M[Metadata] --> E
    P[Play counts] --> C[Collaborative model]
    E --> I[Vector index]
    C --> I
    I --> R[Re-ranker and diversity filter]
    R --> API[API and demo]
```

Offline: train, embed every song, build a FAISS index. Online: look up neighbours, re-rank, remove the seed and duplicates, cap songs per artist.

**API:** `GET /similar/{track_id}?k=10&mode=audio|lyrics|hybrid` and `POST /recommend` with a list of seed tracks. Each result carries `score` and `reasons` (for example "similar timbre", "shared lyric themes").

## 8. Evaluation

| Metric | Measures |
|---|---|
| Recall@10, NDCG@10, MAP@500 | Ranking accuracy |
| Coverage | Share of catalogue ever recommended |
| Intra-list diversity, novelty | Variety and discovery |
| Triplet accuracy | Embedding quality |
| p95 latency | Speed |

**Proposed targets:** R2 beats popularity by at least 2× on NDCG@10; hybrid beats R2 by at least 5%; cold-start content model beats random-within-genre; p95 under 300 ms.

**Human check:** 10 or more listeners rate blind pairs from different models. This needs audio, so run it on the FMA demo.

**Ablations:** audio vs. lyrics vs. both; summary statistics vs. sequences; popularity-sampled vs. hard negatives.

## 9. Product requirements

| ID | Requirement | Priority |
|---|---|---|
| F1 | Search a song by title or artist | Must |
| F2 | Ten similar songs | Must |
| F3 | Switch between sound, lyrics and hybrid | Must |
| F4 | Explain each result | Should |
| F5 | Build a playlist from several seeds | Should |
| F6 | Like and dislike feedback | Could |

## 10. Risks

| Risk | Mitigation |
|---|---|
| Popularity bias | Popularity-aware sampling, coverage metric |
| Old catalogue (dataset dates from 2011) | State it; refresh with newer open data later |
| Old HDF5 tooling and dead services | Convert once to Parquet; no external dependencies |
| Weak similarity labels | Report each proxy separately |
| Listening data privacy | Use anonymised data only; no re-identification |

## 11. Milestones (8 weeks)

1. Data access, joins, overlap report
2. R0–R2 baselines
3. Audio and lyric similarity (C1, C2)
4. Siamese embeddings (C3)
5. Cold start (C4)
6. Two-tower and re-ranker
7. Index, API, demo
8. Listening study and report

## 12. Great ideas

- **Why-slider:** let users weight sound against lyrics.
- **Song bridge:** a smooth path of tracks from song A to song B.
- **Hidden gems** mode that penalises popularity.
- **Cover-song detector** using chroma sequences.
- **Lyric-sound mismatch finder:** cheerful sound with sad words.

## 13. Done when

A reproducible comparison of R0–H1 exists, cold-start results are reported separately, and the demo returns explained recommendations.

## 14. Implementation plan

### Data schema
| Table | Key fields |
|---|---|
| `songs` | track_id, song_id, artist_id, title, year, tempo, loudness, key |
| `segments` | track_id, start, timbre (12), chroma (12) |
| `lyrics` | track_id, word_id, count |
| `plays` | user_hash, song_id, count |
| `embeddings` | track_id, model_version, vector |

### Flow of work
```text
download → verify checksums → HDF5 to Parquet → join IDs → overlap report
→ freeze splits → baselines → content models → hybrid → index → demo
```

### Experiment matrix
| ID | Experiment | Decision |
|---|---|---|
| E1 | ALS factors 32/64/128/256 and α | Collaborative baseline |
| E2 | Audio summary statistics, with and without percentiles | Audio input |
| E3 | Segment length 100/300/500 | Sequence model input |
| E4 | TF-IDF vs. BM25 vs. topic vectors | Lyric representation |
| E5 | Triplet margin and negative sampling | Embedding quality |
| E6 | Two-tower with each modality removed | Value of each signal |
| E7 | Re-ranker on and off | Keep or drop |

### Training defaults
AdamW, learning rate 1e-3, batch 256, embedding size 128, triplet margin 0.2, early stopping on validation NDCG@10, three seeds.

### Repository
```text
soundalike/
├── configs/   ├── data/ (git-ignored)
├── src/{ingest,features,models,index,eval,serve}/
├── tests/     └── reports/
```

### Tests
No held-out interaction appears in training; cold-start artists are unseen; the seed song is never returned; training and serving embeddings match; unknown IDs return a clear 404.

### Monitoring
Track skip and like rates, catalogue coverage, share of popular songs, empty results and latency. Rebuild the index whenever the embedding model changes.

## Open questions

Deadline and team size? Is the full MSD affordable to store and process? Is personalisation required, or only song-to-song similarity?

## References

- [Million Song Dataset](http://millionsongdataset.com/)
- [Balakrishnan and Dixit, CS224d](https://cs224d.stanford.edu/reports/BalakrishnanDixit.pdf) (linked in the brief; not reviewed)
