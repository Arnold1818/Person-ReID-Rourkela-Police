# Architecture and workflow

```mermaid
flowchart TD
    A[Authorized user] --> B[Upload query image]
    B --> C[Preprocessing: resize to 256 × 128]
    C --> D[ResNet-50 backbone]
    D --> E[Projection head]
    E --> F[128-dimensional normalized embedding]
    F --> G[Euclidean distance comparison]
    H[Gallery image embeddings] --> G
    G --> I[Distance threshold and ranking]
    I --> J[Up to five candidate images]
    J --> K[Human review]
```

## Main stages
1. **Query input:** The user uploads an image containing the person to search for.
2. **Preprocessing:** The image is resized to 256 × 128 and converted into a tensor.
3. **Feature extraction:** ResNet-50 acts as the backbone and extracts visual features.
4. **Embedding generation:** A projection head maps the features to a normalized 128-dimensional representation.
5. **Similarity comparison:** Euclidean distance is calculated between query and gallery embeddings. A smaller distance means the embeddings are closer.
6. **Candidate selection:** The application applies its configured distance threshold, sorts candidates by distance, and returns up to five results.
7. **Human review:** An authorized person reviews the candidate images. The output is a shortlist, not a verified identity.

## Training summary
The model uses Batch Hard Triplet Loss. Each batch contains 16 identities and 4 images per identity (64 images total). For each anchor, the loss uses the hardest positive (farthest sample of the same identity) and hardest negative (closest sample of a different identity) within the batch. The described experiment uses a margin of 0.3.

## Application and data components
The application uses Flask and Microsoft SQL Server for gallery/model-related records. Gallery image storage and cached feature arrays are distinct: gallery image records store image data, while NumPy cache files store filenames and extracted gallery features.

This document intentionally omits source code, connection details, database schemas, credentials, and deployment instructions.
