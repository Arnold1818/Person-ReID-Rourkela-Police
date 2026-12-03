
# AI-Based Person Re-Identification System for Rourkela Police

An AI-based Person Re-Identification (Person ReID) system designed to retrieve visually similar person images from a gallery using deep learning.

---

## Project Overview

Person Re-Identification is the task of retrieving images of a person across different camera views or image captures. It aims to identify visually similar appearances despite variations in camera angle, lighting, pose, and image quality.

This project presents a web-based Person Re-Identification system that allows an authorized user to upload a query image and search for visually similar images in a gallery.

The system uses a deep learning model to extract visual features, generate compact feature embeddings, and rank gallery images based on their similarity to the query image.

The application is developed using Flask and integrated with Microsoft SQL Server for gallery and model-related data management.

## Key Features

- **Person Image Search:** Upload a query image to search for visually similar images in the gallery.
- **Deep Feature Extraction:** Uses a ResNet-50-based network to extract discriminative visual features.
- **128-Dimensional Embeddings:** Represents each image using a normalized 128-dimensional feature vector.
- **Similarity-Based Retrieval:** Compares query and gallery embeddings using Euclidean distance.
- **Top-5 Candidate Retrieval:** Ranks eligible gallery images and displays up to five matching candidates.
- **Gallery Management:** Supports gallery image management through the web application.
- **Database Integration:** Uses Microsoft SQL Server for gallery image and model-related records.

## System Architecture

The system consists of two major components:

1. **Model Training Pipeline:** Trains the Person ReID network using Batch Hard Triplet Loss and produces the trained model checkpoint.
2. **Application Pipeline:** Loads the trained model, prepares gallery embeddings, processes uploaded query images, and retrieves ranked candidates.

### Training Workflow

![Training Workflow](documentation/training_workflow.png)

### Application Workflow

![Application Workflow](documentation/app_workflow.png)

### Training Dataflow

![Training Dataflow](documentation/dataflow_in_training_file.png)

### Application Dataflow

![Application Dataflow](documentation/dataflow_in_app_execution.png)

Detailed explanations are available in [System Architecture and Workflow](documentation/architecture-and-workflow.md).

## Model Architecture

The Person ReID network consists of the following components:

| Component | Description |
|---|---|
| Backbone | ResNet-50 |
| Projection Head | Maps extracted features to a compact representation |
| Embedding Dimension | 128 |
| Input Image Size | 256 × 128 |
| Feature Normalization | L2 normalization |
| Distance Metric | Euclidean Distance |

ResNet-50 extracts visual features from the input image, while the projection head converts these features into a 128-dimensional embedding.

These embeddings are used to compare query images with gallery images.

## Training Strategy

The model is trained using **Batch Hard Triplet Loss**, which encourages images belonging to the same identity to have closer embeddings while separating images belonging to different identities.

| Parameter | Configuration |
|---|---|
| Loss Function | Batch Hard Triplet Loss |
| Batch Construction | 16 identities × 4 images |
| Batch Size | 64 |
| Margin | 0.3 |
| Optimizer | Adam |
| Learning Rate | 0.0001 |
| Training Epochs | 10 |

## Similarity Search and Retrieval

After receiving a query image, the application performs the following operations:

1. Resizes the query image to 256 × 128.
2. Converts the image into a tensor.
3. Generates a 128-dimensional embedding using the trained ReID network.
4. Calculates Euclidean distance between the query embedding and gallery embeddings.
5. Applies a configured distance threshold of 1.3.
6. Ranks eligible gallery candidates based on their distances.
7. Displays up to five matching images.

A smaller Euclidean distance indicates greater similarity between two embeddings.

The displayed match confidence is a distance-derived similarity indicator, not a calibrated probability or confirmation of identity.

## Application Screenshots

### Officer Dashboard

![Officer Dashboard](screenshots/officer_dashboard.png)

### Person Search Interface

![Person Search Interface](screenshots/upload_and_search.png)

Additional interface details are available in the [Application Screenshots](screenshots/README.md) section.

## Model Training and Evaluation Results

The following figures represent the reported results from the 10-epoch training and evaluation experiment.

| Metric | Reported Result |
|---|---:|
| Training Loss | ~0.40 → ~0.09 |
| Rank-1 Accuracy | 100% |
| CMC (Ranks 1–5) | 100% |
| Mean Average Precision (mAP) | ~89.5% |

### Training Loss

![Training Loss](results/loss_curve.png)

### Mean Average Precision

![mAP Curve](results/map_curve.png)

### Cumulative Matching Characteristic

![CMC Curve](results/cmc_curve.png)

### Rank-1 Performance

![Rank-1 Performance](results/final_rank1.png)

Further details are available in [Model Training and Evaluation Results](results/README.md).

*Note: These are dataset-specific evaluation results. They should not be interpreted as guaranteed real-world identification accuracy. The evaluation dataset and protocol determine how these metrics should be interpreted.*

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning Framework | PyTorch |
| Feature Extraction | ResNet-50 |
| Web Framework | Flask |
| Database | Microsoft SQL Server |
| Numerical Processing | NumPy |
| Image Processing | PIL / torchvision |

## Repository Structure

```text
Person-ReID-Rourkela-Police/
│
├── README.md
│
├── documentation/
│   ├── architecture-and-workflow.md
│   ├── training_workflow.png
│   ├── app_workflow.png
│   ├── dataflow_in_training_file.png
│   └── dataflow_in_app_execution.png
│
├── screenshots/
│   ├── README.md
│   ├── officer_dashboard.png
│   ├── upload_and_search.png
│   ├── result1.png
│   └── result2.png
│
├── results/
│   ├── README.md
│   ├── cmc_curve.png
│   ├── final_rank1.png
│   ├── loss_curve.png
│   ├── map_curve.png
│   └── pid_distribution.png
│
└── .gitignore
```

## Limitations

- Retrieval performance may vary with changes in camera angle, lighting, pose, occlusion, and image quality.
- Visually similar clothing and appearance can result in incorrect candidate retrieval.
- Similarity scores do not represent verified identity probabilities.
- Performance on the evaluation dataset may differ from performance in real-world surveillance environments.

## Responsible Use

This system is intended as a visual search assistance tool for authorized users. It retrieves visually similar candidates and does not independently establish a person's identity.

All results require human review and must be handled in accordance with applicable privacy, security, and legal requirements.

---

**Project Category:** Deep Learning · Computer Vision · Person Re-Identification
