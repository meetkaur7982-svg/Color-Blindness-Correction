# Simulate Colorblindness and Correct Colors for People with Colorblindness

This script simulates images based on how people with colorblindness would naturally perceive them. You can also vary the degree of colorblindness for simulation. The script can also correct images, making certain colors easier to differentiate for people with colorblindness.

## Features

- **Easy** to set up and run!
- Simulate **Protanopia, Deuteranopia, Tritanopia, and Hybrid Colorblindness (Protanopia + Deuteranopia).**
- **Correct colors** in images for Protanopia, Deuteranopia, and Hybrid Colorblindness.
- **Vary the degree of colorblindness** for both simulation and correction.
- Extremely **fast** processing.
- Use it from the **command line** or as a **Python library**.
- Supports **Daltonization and HSV Shifting algorithms.**

---

## Installing Dependencies

To run this script, you need to install the following Python libraries: Pillow, NumPy, and OpenCV.

```bash
pip install Pillow numpy opencv-python
```

For the Flask web application, install all project dependencies using:

```bash
python -m pip install -r requirements.txt
```

## Verifying the Installation

Once you have downloaded the scripts and installed the dependencies, you can verify the installation.

The `Examples_Check/` folder contains a sample image containing several Ishihara plate images.

Run the following commands:

```bash
# Go to the project directory
cd Simulate-Correct-ColorBlindness

# Run the examples script
python run_examples.py
```

This will run all available algorithms on the example image and save the processed images in the `Examples_Check/` directory.

Check the directory to see the processed images along with the original image.

---

## How to Run the Script

Go to the project directory:

```bash
cd Simulate-Correct-ColorBlindness
```

### Example 1: Simulate Tritanopia and Correct Colors

To simulate Tritanopia and correct an image for Protanopia and Deuteranopia, use:

```bash
python recolor.py ^
-input C:\Users\example_user\pictures\sample.jpg ^
-output C:\Users\example_user\pictures\sample_dir\ ^
-protanopia_degree 0.9 ^
-deuteranopia_degree 0.6 ^
-tritanopia_degree 0.5 ^
-sim_tritanopia ^
-correct_colors
```

### Example 2: Run All Operations

You can use the `-run_all` flag to run all available operations with default degree values.

```bash
python recolor.py ^
-input C:\Users\example_user\pictures\sample.jpg ^
-output C:\Users\example_user\pictures\sample_dir\ ^
-run_all
```

### Example 3: Correct Only Protanopia

To run correction for only Protanopia, set the Deuteranopia degree to `0`.

```bash
python recolor.py ^
-input C:\Users\example_user\pictures\sample.jpg ^
-output C:\Users\example_user\pictures\sample_dir\ ^
-deuteranopia_degree 0 ^
-correct_colors
```

---

## Chrome Webpage Color Filter Extension

See [`chrome_extension/README.md`](chrome_extension/README.md) for installation instructions.

The extension filters webpages open in Google Chrome. It does not alter the entire Windows desktop or other applications.

---

## Running the Web Application (Flask)

This project also includes a Flask-based web application that allows users to access the color blindness simulation and correction features through a browser.

### Requirements

- Python 3.13
- pip

### Setup Instructions (Windows)

**1. Clone the repository**

```bash
git clone https://github.com/meetkaur7982-svg/Color-Blindness-Correction.git
```

**2. Open the project folder**

```bash
cd Color-Blindness-Correction
```

**3. Create a virtual environment**

```bash
py -3.13 -m venv venv
```

**4. Activate the virtual environment**

```powershell
.\venv\Scripts\Activate.ps1
```

**5. Install dependencies**

```bash
python -m pip install -r requirements.txt
```

**6. Run the Flask application**

```bash
python app.py
```

**7. Open the application**

Open your browser and visit:

http://127.0.0.1:5000

The web application will now run locally on your computer.

---

## Project Screenshots

### 1. Home Page

![Home Page](home%20page.png)

### 2. Color Blindness Correction

![Corrected Image After Conversion](corrected%20image%20after%20conversion.png)

![Corrected Image in Live Webcam](corrected%20image%20in%20live%20webcam.png)

### 3. Before and After Result

![Before Extension](before%20extension.png)

![Applying Chrome Extension](applying%20chrome%20extension.png)

![Result Screenshot](Screenshot%202026-11-25%20214527.png)

---

## Project Presentation

[View Project Presentation (PDF)](ColorVision_Final_Presentation.pdf)

---

## Original Project Credit

This repository is based on the original color blindness simulation and correction project. Credit goes to the original project creator for the existing implementation and algorithms. This repository includes local setup changes and Flask web application configuration.