# Handwritten Digits Recognition

This repository contains a **live demo and project** demonstrating the usage of **handwritten digit recognition** using web technologies and machine learning models.

The main goal is to allow users to **draw digits (0-9) on a web interface** and get real-time predictions powered by machine learning running directly in the browser.

---

## Live Demo

You can try the live demo here:  

*(Include your demo link if hosted online)*

---

## Features

- Draw digits using mouse or touch input on a canvas.
- Real-time prediction of handwritten digits.
- Visualization of prediction probabilities using charts.
- Entirely client-side — no backend required.
- Uses **TensorFlow.js** and optionally **Transformers.js** for inference.

---

## Technologies Used

- **HTML, CSS, JavaScript** – Frontend interface and drawing canvas.
- **TensorFlow.js** – Loads pre-trained CNN models for MNIST digit recognition directly in the browser.
- **Transformers.js** – Optional support for transformer-based models if extended for advanced digit recognition or OCR tasks.
- **Chart.js** – Visualization of model prediction probabilities.
- **Bootstrap 4** – Styling and responsive design.

---

## How It Works

1. **Drawing on Canvas**
   - Users draw digits on a `<canvas>` element.
   - Mouse/touch events capture strokes to form the digit image.

2. **Preprocessing**
   - The canvas image is converted to grayscale.
   - Resized to **28x28 pixels** to match MNIST dataset input.
   - Pixel values are normalized to the `[0, 1]` range.
   - Reshaped into a tensor suitable for the model.

3. **Model Inference**
   - Pre-trained CNN model (MNIST) is loaded via **TensorFlow.js**.
   - Input tensor is fed to the model, producing a **probability vector** for digits 0-9.
   - The **highest probability** determines the predicted digit.

4. **Displaying Predictions**
   - Predicted digit is displayed on the page.
   - Probability distribution is shown in a chart using **Chart.js**.

---

## Folder Structure


HandWritten-Digits-Recognition/
│
├─ index.html # Main demo page
├─ js/
│ ├─ digit-recognition.js # JS logic for canvas, preprocessing, and prediction
│ └─ chart.min.js # Chart.js for visualization
├─ style/
│ └─ digit.css # Styling for demo
├─ res/
│ └─ man1.jpg # Header/demo image
└─ README.md

yaml
Copy code

---

## Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/HandWritten-Digits-Recognition.git
cd HandWritten-Digits-Recognition
Open the demo

Simply open index.html in a modern browser (Chrome/Edge/Firefox).

Ensure internet connection if using a hosted TensorFlow.js model or Hugging Face API.

Draw and Predict

Draw a digit (0-9) on the canvas.

Click Predict to see the model’s prediction and probability chart.

Notes
The project uses client-side ML, so all computation is done in your browser.

Optional: You can replace the CNN MNIST model with transformers-based models via Transformers.js for experimentation with more advanced digit recognition pipelines.

License
This project is open-source under the MIT License.

pgsql
Copy code

If you want, I can also **add a ready-to-use example section for Transformers.js integration** in this README so users can run Hugging Face models directly in the browser for digit recognition.  

Do you want me to do that too?






