# Results

## Model Performance

| Epoch | Train NLL | Val NLL | Val BPD |
|-------|-----------|---------|---------|
| 1 | 4.37 | 4.28 | 6.17 |
| 5 | 3.72 | 3.69 | 5.32 |
| 10 | 3.60 | 3.59 | 5.18 |
| 15 | 3.57 | 3.59 | 5.18 |

**Best validation:** 5.18 bits/dimension

## Training Configuration

- Hidden channels: 128
- Residual blocks: 15
- Kernel size: 7x7 (first layer), 3x3 (residual)
- Optimizer: Adam (lr=0.001)
- Batch size: 32
- Epochs: 15

## Comparison with Paper

| Model | CIFAR-10 BPD (Paper) | Our Implementation |
|-------|---------------------|-------------------|
| PixelCNN | 3.14 | 5.18 |

Note: Our simplified implementation uses fewer layers and was trained for fewer epochs. The paper uses deeper architectures with more training.
