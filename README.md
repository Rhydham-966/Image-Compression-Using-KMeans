# 🖼️ Image Compression using K-Means Clustering

Compress images efficiently using the **K-Means Clustering** algorithm. This project demonstrates how unsupervised machine learning can reduce the number of unique colors in an image while preserving its overall appearance, resulting in significant storage savings.

---

## 📌 Project Overview

Image compression is the process of reducing the size of an image while maintaining acceptable visual quality. In this project, **K-Means Clustering** is used to group similar colors together and replace each pixel with the color of its assigned cluster centroid.

Instead of storing millions of unique colors, the compressed image stores only a fixed number of representative colors (`K`), greatly reducing the image complexity.

---

## 🚀 Features

- Image compression using K-Means Clustering
- Color quantization
- Comparison between original and compressed images
- Visualization of compression results
- Simple and beginner-friendly implementation
- Implemented in Python using Jupyter Notebook

---

## 🧠 Machine Learning Concept

This project uses **K-Means Clustering**, an unsupervised machine learning algorithm.

### How it works

1. Read the input image.
2. Convert every pixel into a data point represented by its RGB values.
3. Choose the number of clusters (**K**).
4. Randomly initialize K cluster centroids.
5. Assign each pixel to the nearest centroid.
6. Update centroids by computing the mean of all assigned pixels.
7. Repeat until convergence.
8. Replace every pixel with the RGB value of its centroid.
9. Generate the compressed image.

---

## 🛠️ Technologies Used

- Python
- NumPy
- Matplotlib
- Scikit-Learn
- Scikit-Image
- Pillow
- Jupyter Notebook

---

## 📂 Project Structure

```
Image-Compression-Using-KMeans/
│
├── k-means-clustering-image-compression.ipynb
├── dog.jpg
├── dog_kmean.png
├── README.md
└── requirements.txt
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Image-Compression-Using-KMeans.git
```

Move into the project folder

```bash
cd Image-Compression-Using-KMeans
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
k-means-clustering-image-compression.ipynb
```

---

## 📊 Workflow

```
Input Image
      │
      ▼
Extract RGB Values
      │
      ▼
Apply K-Means Clustering
      │
      ▼
Find Cluster Centroids
      │
      ▼
Replace Pixel Colors
      │
      ▼
Compressed Image
```

---

## 📈 Advantages

- Reduces image storage requirements
- Easy to implement
- Fast clustering algorithm
- Demonstrates a practical application of unsupervised learning
- Useful for image preprocessing and visualization

---

## ⚠️ Limitations

- Compression quality depends on the chosen value of **K**
- Very small values of K may lose image details
- Larger K preserves quality but offers less compression
- K-Means may converge to a local optimum depending on centroid initialization

---

## 📷 Sample Result

Original Image

- Full color image with thousands of unique RGB values.

Compressed Image

- Image reconstructed using only **K representative colors**, significantly reducing storage while maintaining visual similarity.

---

## 📚 Concepts Covered

- Unsupervised Learning
- K-Means Clustering
- Color Quantization
- Euclidean Distance
- RGB Color Space
- Image Processing
- Machine Learning Applications

---

## 🔮 Future Improvements

- Interactive selection of K
- Compare different compression ratios
- Compute PSNR and SSIM metrics
- Support multiple image formats
- Build a Streamlit web application
- GPU acceleration for larger images

---

## 👨‍💻 Author

**Rhydham Shah**

B.Tech Computer Engineering  
Machine Learning & Competitive Programming Enthusiast

---

## ⭐ If you found this project helpful, consider giving it a star!