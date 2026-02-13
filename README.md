# AI-Object-Detector-with-two-object
https://teachablemachine.withgoogle.com/models/ap7JNllB8/
# Teachable Machine Image Classification Model
![mobile and charger](https://github.com/user-attachments/assets/ddc888c5-6f5c-481f-a315-619019c88855)
![mobile only](https://github.com/user-attachments/assets/f2a09918-15c8-4ada-817d-1e7a3ce9c50e)

This repository contains an Image Classification model trained using [Google Teachable Machine](https://teachablemachine.withgoogle.com/). The model is capable of recognizing different classes of images in real-time through a web browser.

## 🚀 Live Model Link
You can test the live model directly here:
**[https://teachablemachine.withgoogle.com/models/ap7JNllB8/](https://teachablemachine.withgoogle.com/models/ap7JNllB8/)**

---

## 📂 Project Structure
* `model/`: (If exported) Contains `model.json`, `metadata.json`, and weights.
* `index.html`: A basic interface to run the model using your webcam.
* `README.md`: Project documentation.

## 🛠 How to Use
To integrate this model into your own website or application, follow these steps:

### 1. Include Dependencies
Add the following script tags to your HTML file:
```html
<script src="[https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest/dist/tf.min.js](https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest/dist/tf.min.js)"></script>
<script src="[https://cdn.jsdelivr.net/npm/@teachablemachine/image@latest/dist/teachablemachine-image.min.js](https://cdn.jsdelivr.net/npm/@teachablemachine/image@latest/dist/teachablemachine-image.min.js)"></script>
