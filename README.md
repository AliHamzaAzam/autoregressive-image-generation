# PixelRNN: Autoregressive Image Generation

Implementation of autoregressive image generation models from the PixelRNN paper (van den Oord et al., 2016) trained on [CIFAR-10](https://huggingface.co/datasets/cifar10) with PyTorch.

## Features

- PixelCNN with masked convolutions
- Gated activation units
- Residual connections
- Bits-per-dimension evaluation metric
- Image completion demonstrations

## Project Structure

```
autoregressive-image-generation/
├── pixelrnn.ipynb       # Main notebook with implementation
├── RESULTS.md           # Detailed results
├── requirements.txt     # Python dependencies
└── README.md
```

## Installation

```bash
pip install -r requirements.txt
```

## Usage

Open `pixelrnn.ipynb` in Jupyter Notebook and run all cells.

The notebook will:
1. Load and preprocess CIFAR-10 dataset
2. Implement PixelCNN with masked convolutions
3. Train model to predict pixel distributions
4. Evaluate using bits-per-dimension metric
5. Generate image completions

## Model Architecture

```
PixelCNN(
  MaskedConv2d(3, 128, 7x7, mask='A')  # First layer
  ResidualBlock x 15                    # Gated residual blocks
  Conv2d(128, 256*3, 1x1)              # Output: 256 values per channel
)
```

## Results

See [RESULTS.md](RESULTS.md) for detailed training metrics.

**Quick summary:** Achieved 5.18 bits/dimension on CIFAR-10 validation set.

## References

van den Oord, A., Kalchbrenner, N., & Kavukcuoglu, K. (2016). Pixel Recurrent Neural Networks. ICML.

## License

[MIT License](LICENSE) - Ali Hamza Azam, 2025
