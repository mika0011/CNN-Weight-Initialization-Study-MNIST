# CNN-Weight-Initialization-Study-MNIST
This project investigates the impact of weight initialization techniques on the performance of Convolutional Neural Networks (CNNs) for handwritten digit recognition using the MNIST dataset.

## Models Evaluated

1. Default TensorFlow/Keras Initialization
2. Custom Random Uniform Initialization
The study compares convergence behavior, validation accuracy, validation loss, and classification performance using confusion matrix analysis.

## Dataset

- MNIST handwritten digit dataset
- 70,000 grayscale images
- 10 classes (digits 0–9)
  
## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

  
## CNN Architecture-
- Conv2D (32 filters, 3×3, ReLU)
- MaxPooling2D (2×2) 
- Conv2D (64 filters, 3×3, ReLU) 
- MaxPooling2D (2×2) 
- Flatten Layer 
- Dense Layer (64 neurons, ReLU) 
- Output Layer (10 neurons, Softmax) 


## Experimental Results

| Model | Validation Accuracy |
|---------|---------|
| Default Initialization | ~99% |
| Custom Initialization | ~80% |

### Key Findings

- Default initialization achieved superior convergence.
- Custom initialization resulted in unstable training behavior.
- Weight initialization significantly affects CNN performance.
