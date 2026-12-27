# NEURALCANVAS – Deep Learning for Artistic Image Processing

## Project Overview
NeuralCanvas is a Deep Learning project that implements **Neural Style Transfer (NST)** using a pretrained VGG-19 Convolutional Neural Network. It combines the content of one image with the artistic style of another to generate a stylized image.

## Objectives
- Implement Neural Style Transfer using VGG-19.
- Extract content and style features from images.
- Calculate content loss and style loss using Gram matrices.
- Generate artistic images using the Adam optimizer.

## Technologies Used
- Python
- PyTorch
- VGG-19
- NumPy
- Matplotlib
- PIL (Pillow)

## Methodology
1. Load the content and style images.
2. Resize and normalize the images.
3. Extract features using pretrained VGG-19.
4. Calculate content loss and style loss.
5. Optimize the generated image using Adam.
6. Save and display the final stylized image.

## Project Configuration
- Content Layer: `conv4_2`
- Style Layers: `conv1_1`, `conv2_1`, `conv3_1`, `conv4_1`, `conv5_1`
- Image Size: 512 × 512
- Optimizer: Adam
- Learning Rate: 0.02
- Iterations: 500

## Project Files
- `Neural_Canvas.ipynb` – Project source code and implementation.
- `images/` – Contains input images, preprocessed images, generated output images and loss graphs.

## Repository Structure

```text
NeuralCanvas-Neural-Style-Transfer/
│
├── images/
│   ├── final_output.png
│   ├── input_images.png
│   ├── loss_graphs.png
│   ├── mountain.jpg
│   ├── nst_result.png
│   ├── preprocessed_images.png
│   └── style_image.jpg
│
├── Neural_Canvas.ipynb
└── README.md
```

## Expected Output
The system generates an artistic image by preserving the main structure of the content image while applying textures, colours and patterns from the style image.

## Applications
- Digital Art
- Photography
- Graphic Design
- Creative Image Editing

## Conclusion
This project demonstrates the application of deep learning in artistic image processing using Neural Style Transfer and a pretrained VGG-19 model.

---
**Project Title:** NEURALCANVAS – DEEP LEARNING FOR ARTISTIC IMAGE PROCESSING
