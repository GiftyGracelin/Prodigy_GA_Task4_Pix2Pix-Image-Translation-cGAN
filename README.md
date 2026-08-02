# Task-04: Image-to-Image Translation using Pix2Pix (cGAN)

## 📌 Overview

This project implements an **Image-to-Image Translation** model using a **Conditional Generative Adversarial Network (cGAN)** called **Pix2Pix**. The model learns a mapping from an input image to a target image using paired training data. It utilizes a **U-Net Generator** and a **PatchGAN Discriminator** to generate realistic translated images.

This project was completed as part of the **Prodigy InfoTech Generative AI Internship (Task-04)**.

---

## 🚀 Features

- Image-to-Image Translation using Pix2Pix
- Conditional GAN (cGAN) implementation
- U-Net based Generator
- PatchGAN Discriminator
- Data preprocessing and augmentation
- Model training using TensorFlow
- Generate translated images from test inputs
- Save trained model and generated outputs

---

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab

---

## 📂 Dataset

**Facades Dataset**

The dataset consists of paired images where one half represents the input image and the other half represents the corresponding target image.

Dataset Source:
https://people.eecs.berkeley.edu/~tinghuiz/projects/pix2pix/datasets/

---

## 📁 Project Structure

```
Task-04-Pix2Pix-Image-Translation/
│
├── Pix2Pix_Image_Translation_cGAN.ipynb
├── README.md
├── requirements.txt
├── outputs/
│   └── training_result.png
└── model.png
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/GiftyGracelin/Prodigy_GA_Task4_Pix2Pix-Image-Translation-cGAN.git
```

Go to the project directory:

```bash
cd Task-04-Pix2Pix-Image-Translation
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run

1. Open the notebook in **Google Colab** or **Jupyter Notebook**.
2. Run all the cells in order.
3. The notebook will:
   - Download the Facades dataset
   - Preprocess the images
   - Build the Pix2Pix model
   - Train the Generator and Discriminator
   - Generate translated images
4. The generated output image will be saved in the `outputs` folder.

---

## 📊 Model Architecture

### Generator
- U-Net Architecture
- Skip Connections
- Encoder-Decoder Network

### Discriminator
- PatchGAN
- Classifies local image patches
- Distinguishes between real and generated image pairs

---

## 📈 Results

The trained model successfully translates input images into corresponding target images using supervised image-to-image translation.

Example output:

- Input Image
- Ground Truth Image
- Generated Image

The generated result is saved as:

```
outputs/training_result.png
```

---

## 🌍 Applications

- Sketch to Photo Translation
- Semantic Segmentation
- Satellite Image Translation
- Medical Image Processing
- Day to Night Conversion
- Map Generation
- Artistic Style Translation

---

## 📚 References

1. TensorFlow Pix2Pix Tutorial  
https://www.tensorflow.org/tutorials/generative/pix2pix

2. GeeksforGeeks – Conditional Generative Adversarial Networks  
https://www.geeksforgeeks.org/deep-learning/conditional-generative-adversarial-network/

---

## 👩‍💻 Author

**Gifty Gracelin I**

Generative AI Intern – Prodigy InfoTech

---

This project is developed for educational and learning purposes as part of the **Prodigy InfoTech Generative AI Internship**.
