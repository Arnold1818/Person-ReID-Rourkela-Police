# Results and evaluation

Place final, non-sensitive training curves and evaluation plots in this folder.

## Figures to verify before publishing
The latest figures discussed during project preparation were:
- Training epochs: 10
- Training loss: approximately 0.40 to 0.09
- Rank-1: 100%
- CMC at ranks 1–5: 100%
- mAP: approximately 89.5%

Confirm that all figures come from the same final checkpoint and evaluation run. Document the dataset name/version, query/gallery split, evaluation protocol, number of query and gallery images, whether results are from validation or test data, and evaluation date.

Do not describe Rank-1 as real-world identification accuracy.

Suggested filenames:
- `training-loss.png`
- `cmc-curve.png`
- `evaluation-summary.png`
