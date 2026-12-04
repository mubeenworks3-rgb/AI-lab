# Laboratory 8 Report: CNN Digits and Fruits

## Part A: Digit CNN

The digit CNN was trained for 10 epochs with the existing 90/10 train-validation split.

- Augmented validation accuracy: approximately 97.69%
- No-augmentation validation accuracy: approximately 98.57%
- The augmented run was slower and did not outperform the plain run in this trial.

### Exercise 1

A comparison of validation-loss curves was generated for identical digit architectures trained with and without augmentation. In the latest run, the no-augmentation model reached 98.57% validation accuracy in about 152 seconds. The augmented model reached 97.69% validation accuracy in about 218 seconds.

### Exercise 2

The two most confused pairs in the latest run were:

- 7-9: 12 combined errors
- 3-5: 9 combined errors

Both pairs share shape features. Handwritten 7 and 9 may share strong upper strokes and ambiguous lower curves, while 3 and 5 share upper and lower curves that can become difficult to distinguish after shifts or thin strokes.

### Exercise 3

The first convolutional layer was increased from 8 to 32 filters.

| Model | Parameters | Training time | Validation accuracy |
|---|---:|---:|---:|
| 8 filters | 204,906 | 167.4 s | 97.74% |
| 32 filters | 208,986 | 224.6 s | 98.29% |

The wider model added 4,080 parameters, approximately 2.0%, and 57.1 seconds of training time. Validation accuracy improved by 0.55 percentage points. This trade is modestly worthwhile when that accuracy gain matters, but it does not provide a large enough improvement to justify the increased cost for every deployment.

## Part B: Fruit CNN

The fruit implementation is included in `CNN_fruits.ipynb` with a 70/15/15 resplit, augmentation, a five-class softmax output, test evaluation, class-index saving, and least-confident test-image selection.

The fruit source dataset was not present in this workspace, so a fruit test accuracy and trained fruit `.h5` model cannot be reported yet without inventing results. Place the five fruit class folders under `Fruits Classification/`, then run `CNN_fruits.ipynb`.

## Two-Dataset Comparison

| Aspect | Digits | Fruits |
|---|---|---|
| Input | 28 x 28 grayscale | 100 x 100 RGB |
| Classes | 10 | 5 |
| Main signal | Stroke shape | Shape plus colour |
| Label-preserving flips | Disabled | Horizontal flip enabled |
| Validation/test data | CSV split | Directory split required |

## Deliverable Status

- `CNN_digits.ipynb`: available and executed
- `CNN_fruits.ipynb`: implementation template ready; execution blocked by missing fruit images
- `data_splitting.ipynb`: implementation ready
- `models/`: no fruit model generated until the dataset is available
- `figures/`: digit figures can be exported from the executed notebook outputs
