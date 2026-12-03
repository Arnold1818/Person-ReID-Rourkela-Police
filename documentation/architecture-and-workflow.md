
# System Architecture and Workflow

The Person Re-Identification system consists of two major components: the model training pipeline and the Flask-based application pipeline. The training component develops the ReID model, while the application component uses the trained model to retrieve visually similar person images from the gallery.

## 1. Overall Training Workflow

The training pipeline uses the prepared person ReID dataset to train a ResNet-50-based network. The network learns discriminative visual representations using Batch Hard Triplet Loss.

![Training Workflow](training_workflow.png)

The main stages include:

1. Loading and preprocessing the training, query, and gallery images.
2. Extracting visual features using the ResNet-50 backbone.
3. Generating 128-dimensional embeddings through the projection head.
4. Training the network using Batch Hard Triplet Loss.
5. Evaluating retrieval performance using Rank-1 accuracy, CMC, and mAP.
6. Saving the trained model checkpoint.

## 2. Application Workflow

The Flask application loads the trained ReID model and prepares the gallery features before handling person search requests.

![Application Workflow](app_workflow.png)

The application performs the following operations:

1. Imports the required libraries and project modules.
2. Loads the trained model checkpoint.
3. Prepares the gallery images and extracts their embeddings.
4. Starts the Flask server.
5. Accepts a query image uploaded by the user.
6. Generates the query embedding and compares it with gallery embeddings.
7. Ranks the candidates and displays the matching results.

## 3. Training Pipeline: External Files and Data

The training script depends on external dataset folders, pretrained ResNet-50 weights, and supporting Python modules.

![Training Dataflow](dataflow_in_training_file.png)

The training process uses the dataset and supporting components to generate the trained model checkpoint, training graphs, and retrieval evaluation outputs. The training script also interacts with SQL Server for model-related storage.

## 4. Application Pipeline: External Files, Folders, and Databases

The Flask application interacts with supporting Python modules, HTML templates, image folders, SQL Server tables, and local model/cache files.

![Application Dataflow](dataflow_in_app_execution.png)

The main components include:

- **Python modules:** `training.py`, `model.py`, `insert_gallery.py`, and `build_Gallery.py`.
- **SQL Server:** Stores gallery image records and model-related records.
- **HTML templates:** Provide the home page, search results page, and gallery upload interface.
- **Image folders:** Maintain gallery images and uploaded query images.
- **Model and cache files:** Store the trained model checkpoint and precomputed gallery features.

## 5. Model Architecture and Retrieval

The ReID network uses ResNet-50 as its feature extraction backbone, followed by a projection head that generates normalized 128-dimensional embeddings.

For a query image and each gallery image, the system calculates Euclidean distance between their embeddings. A smaller distance indicates greater visual similarity.

The application applies a configured distance threshold of 1.3, ranks eligible candidates, and displays up to five results for human review.

## 6. Responsible Use

The retrieved images represent visually similar candidates, not verified identities. Results must be reviewed by authorized personnel before any further action.
