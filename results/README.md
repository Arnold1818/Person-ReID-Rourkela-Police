
# Model Training and Evaluation Results

This section presents the training progress and retrieval performance of the Person Re-Identification model.

The model was trained using a ResNet-50 backbone and a projection head that generates 128-dimensional feature embeddings. Batch Hard Triplet Loss was used to learn discriminative representations of person images.

## 1. Training Loss

![Training Loss](loss_curve.png)

The training loss measures how effectively the model learns to bring images of the same identity closer in the embedding space while separating images belonging to different identities.

The training loss decreased from approximately **0.40 to 0.09** over 10 epochs, indicating improvement in the model's training objective.

## 2. Mean Average Precision (mAP)

![mAP Curve](map_curve.png)

Mean Average Precision evaluates the overall quality of ranked retrieval results across query images. It considers the positions of relevant gallery images in the ranked results.

The reported mAP improved from approximately **69.5% to 89.5%** during training.

## 3. Cumulative Matching Characteristic (CMC)

![CMC Curve](cmc_curve.png)

The CMC curve measures the percentage of query images for which at least one correct gallery match appears within a specified rank.

The reported evaluation achieved 100% matching accuracy across ranks 1–5.

## 4. Rank-1 Performance

![Rank-1 Performance](final_rank1.png)

Rank-1 accuracy measures the percentage of query images for which the highest-ranked gallery result belongs to the correct identity.

The reported Rank-1 accuracy was **100%**.

## 5. Dataset Identity Distribution

![PID Distribution](pid_distribution.png)

The identity distribution illustrates the number of images associated with different person identities in the dataset. This provides an overview of the image distribution used in the ReID experiment.

## Evaluation Summary

| Evaluation Metric | Reported Result |
|---|---:|
| Training Epochs | 10 |
| Initial Training Loss | ~0.40 |
| Final Training Loss | ~0.09 |
| Rank-1 Accuracy | 100% |
| CMC (Ranks 1–5) | 100% |
| Final mAP | ~89.5% |

## Notes on Evaluation

These results represent performance under the specific dataset and evaluation protocol used in the experiment. They should not be interpreted as guaranteed real-world identification accuracy.

Person Re-Identification produces visually similar candidates rather than verified identities. All retrieved results require appropriate human review.
