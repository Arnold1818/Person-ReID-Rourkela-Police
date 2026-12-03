# AI-Based Person Re-Identification System for Rourkela Police

> **Documentation-only project showcase.** This repository intentionally excludes source code, model weights, datasets, database backups, credentials, and operational police records.

## Project overview
Person Re-Identification (Person ReID) retrieves visually similar images of a person across different camera views or image captures. This project accepts a query image, compares its learned visual representation with gallery-image representations, and displays the closest candidates for human review.

The system is intended to assist authorized personnel in narrowing a visual search. A similarity match is **not proof of identity** and must not be treated as conclusive identification.

## Key features
- Upload a query image for person search.
- Extract visual features using a ResNet-50-based network.
- Generate a normalized 128-dimensional embedding.
- Compare query and gallery embeddings using Euclidean distance.
- Apply a configured distance threshold and display up to five candidates.
- Manage gallery images through the application and database integration.

## How it works
1. An authorized user uploads a query image.
2. The image is resized to **256 × 128** and converted into a tensor.
3. ResNet-50 extracts visual features.
4. A projection head maps the features to a normalized **128-dimensional embedding**.
5. Euclidean distance compares the query embedding with gallery embeddings.
6. Candidates are filtered, ranked, and up to five results are displayed.
7. An authorized human reviewer examines the candidates.

See [Architecture and workflow](documentation/architecture-and-workflow.md).

## Model and training approach

| Component | Description |
|---|---|
| Backbone | ResNet-50 |
| Embedding dimension | 128 |
| Input image size | 256 × 128 |
| Training objective | Batch Hard Triplet Loss |
| Batch construction | 16 identities × 4 images (64 images) |
| Triplet margin | 0.3 |
| Optimizer | Adam |
| Learning rate | 0.0001 |

## Reported evaluation results

The latest figures discussed during project preparation were:

| Metric | Reported result |
|---|---:|
| Training epochs | 10 |
| Training loss | approximately 0.40 → 0.09 |
| Rank-1 | 100% |
| CMC at ranks 1–5 | 100% |
| mAP | approximately 89.5% |

**Verify these values against your final evaluation run before publishing.** Add the dataset name, query/gallery split, evaluation protocol, and evaluation date. These dataset-specific retrieval metrics do not imply 100% real-world identification accuracy.

Put final, non-sensitive graphs in `results/`.

## Technology
Python · PyTorch · ResNet-50 · Flask · Microsoft SQL Server · NumPy

## Application screenshots
Add sanitized screenshots to `screenshots/`. Suggested files:

| Screenshot | File |
|---|---|
| Login page | `screenshots/login.png` |
| Dashboard | `screenshots/dashboard.png` |
| Gallery management | `screenshots/gallery.png` |
| Search page | `screenshots/search.png` |
| Search results | `screenshots/results.png` |

Embed an image after adding it, for example:
`![Search page](screenshots/search.png)`

Use synthetic/anonymized records. Do not publish identifiable faces or personal information without authorization and consent.

## Demo
Add a short, approved, sanitized demo video or link here. Do not publish operational footage or personal information.

## Limitations and responsible use
- Similarity scores are not calibrated probabilities.
- A lower Euclidean distance indicates closer embeddings; it does not prove identity.
- Results may be affected by pose, camera angle, lighting, occlusion, image quality, and clothing changes.
- Outputs require human review and must be used only by authorized personnel under applicable law and policy.
- Evaluation metrics depend on the dataset and protocol and should not be generalized automatically to real-world conditions.

## Repository contents
This is a **showcase-only repository** containing documentation and, when added, approved screenshots and result visualizations. It does not publish implementation code or operational assets.

```text
Person-ReID-Rourkela-Police/
├── README.md
├── documentation/
│   └── architecture-and-workflow.md
├── results/
│   └── README.md
└── screenshots/
    └── README.md
```

## Acknowledgement
Add your institution, department, supervisor acknowledgement, and collaborators only in a form approved for public sharing.
