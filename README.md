# ResNet-18 CIFAR-10 BatchNorm Ablation

A controlled ablation study: does BatchNorm actually help a ResNet-18-style classifier on CIFAR-10?

## Setup
- ResNet-18-style CNN, 10,000 train / 2,000 test images, 5 epochs
- SGD, learning rate 0.01, momentum 0.9, batch size 64, seed 42, CPU training
- Model A: with BatchNorm (11,173,962 parameters)
- Model B: identical, BatchNorm removed (11,169,162 parameters)

## Results
| Model | Train accuracy | Test accuracy | Test loss |
|---|---|---|---|
| A — with BatchNorm | 74.58% | **55.85%** | 1.3763 |
| B — without BatchNorm | 40.17% | 42.80% | 1.5358 |

BatchNorm improved test accuracy by about 13 percentage points under identical training conditions.

## Run
Open `labA3_ResNet18_CIFAR10.ipynb` and run all cells. CIFAR-10 downloads automatically via torchvision.

By Hassan Farooq, BS Artificial Intelligence, COMSATS University Islamabad.
