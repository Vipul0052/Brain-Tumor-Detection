# Brain Tumor Detection

### Dataset:
- The dataset contains MRI images, divided into two categories: **tumor** and **non-tumor**.
- Preprocessing techniques are applied to the dataset to ensure optimal model performance.

## Setup Instructions

## Model Architecture

The model used in this project is a **Convolutional Neural Network (CNN)** built using **PyTorch**. The architecture has been optimized for image classification tasks and consists of several layers:

### Key Layers:
- **Convolutional Layers**: For feature extraction from MRI images.
- **Max Pooling Layers**: For downsampling and reducing spatial dimensions.
- **Fully Connected Layers**: For classification.
- **Softmax Activation**: To produce the output probability of each class (Tumor/Non-Tumor).

## Data Preprocessing

To ensure the CNN model performs optimally, the following preprocessing steps are applied:
- **Grayscale Conversion**: All MRI images are converted to grayscale.
- **Resizing**: Images are resized to 64x64 pixels for uniformity.
- **Normalization**: Each pixel value is normalized to a range of [0, 1].
- **Data Augmentation**: Techniques like random rotation, flipping, and zooming are applied to expand the dataset and prevent overfitting.

## Future Enhancements

- **Integration with Cloud Platforms**: Deploy the app on Heroku or AWS for wider accessibility.
- **Mobile Application**: Develop a mobile app to upload MRI images and get predictions on the go.
- **Transfer Learning**: Incorporate pre-trained models like ResNet to further improve accuracy.

---