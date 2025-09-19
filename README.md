# 🖼️ Background Remover with Google Colab

This is a simple Google Colab project that allows you to upload an image and automatically remove its background using AI (powered by the [`rembg`](https://github.com/danielgatis/rembg) library).

---

## 📌 Features

- Upload any image (`.jpg`, `.png`, etc.)
- Automatically remove the background using AI
- Output image with **transparent background**
- Display and download the processed image
- Works entirely in your browser (via Google Colab)

---

## 🚀 How to Use

1. **Open the Colab Notebook**  
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

2. **Run All Cells**  
   Click on `Runtime > Run all` or press `Ctrl+F9`.

3. **Upload Your Image**  
   Upload an image when prompted.

4. **Download the Output**  
   The background-removed image will be displayed and a download link will be provided.

---

## 🛠️ Installation (if you run locally)

If you prefer to run this script locally using Python, install the required packages:

```bash
pip install rembg[cli] onnxruntime pillow
