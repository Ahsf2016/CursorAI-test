# Flower Recognition using Deep Learning

This project demonstrates flower classification using Convolutional Neural Networks (CNN) and Transfer Learning with VGG16.

## Dataset

The project uses the Flower Photos dataset containing images of 5 flower categories:
- Daisy
- Sunflowers
- Tulips
- Dandelion
- Roses

## Setup Instructions

### 1. Google Colab Setup
1. Open Google Colab
2. Go to **Runtime** → **Change runtime type** → Select **T4 GPU**
3. Upload `flower_photos.zip` to your Google Drive

### 2. Run the Notebook
- Open `flower_recognition.ipynb` in Google Colab
- Run all cells sequentially
- The notebook will:
  - Mount Google Drive
  - Unzip the dataset
  - Load and preprocess images
  - Train two models (Custom CNN and VGG16)
  - Display results and comparisons

## Model Architectures

### Custom CNN
- Data Augmentation (RandomFlip, RandomRotation, RandomZoom)
- 4 Convolutional layers (32, 64, 96, 96 filters)
- MaxPooling after each Conv layer
- Fully connected layer with 512 neurons
- Output layer with 5 classes (softmax)

### VGG16 Transfer Learning
- Pre-trained VGG16 base (frozen)
- Flatten layer
- Dense layer (32 neurons)
- Dropout (0.5)
- Output layer with 5 classes (softmax)

## Training Parameters
- Image size: 150x150x3
- Batch size: Default (32)
- Epochs: 50
- Optimizer: Adam
- Loss function: Categorical Crossentropy
- Train/Test split: 80/20
- Validation split: 10% of training data

## Results

The notebook will display:
- Training and validation loss curves
- Training and validation accuracy curves
- Test set performance metrics
- Sample predictions with visualizations
- Comparison between Custom CNN and VGG16 models

## File Structure

```
/workspace/
├── flower_recognition.ipynb    # Main notebook
├── README.md                    # This file
└── flower_photos/               # Dataset (after unzipping)
    ├── daisy/
    ├── sunflowers/
    ├── tulips/
    ├── dandelion/
    └── roses/
```

## Requirements

- TensorFlow 2.x
- Keras
- NumPy
- Matplotlib
- OpenCV (cv2)
- scikit-learn
- Google Colab (for GPU support)

## Usage

1. Upload the dataset to Google Drive
2. Open the notebook in Google Colab
3. Ensure GPU is enabled
4. Run all cells
5. View results and model comparisons

## Expected Outputs

- Training progress for both models
- Loss and accuracy plots
- Test accuracy scores
- Sample prediction visualizations
- Saved model files (.h5 format)

## Notes

- Training 50 epochs may take 15-30 minutes depending on GPU availability
- The VGG16 model typically achieves higher accuracy due to pre-trained weights
- You can adjust epochs, batch size, and model architecture as needed
- Models are saved automatically after training

## License

This is an educational project for demonstrating flower classification using deep learning.
