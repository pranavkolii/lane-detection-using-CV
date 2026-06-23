# Perception for Autonomous Robots
## Autonomous Lane Detection and Road Curvature Estimation Pipeline

This project implements a complete computer vision pipeline for autonomous lane detection and road curvature estimation, mimicking the lane-departure warning systems found in modern self-driving cars. It processes video frames to isolate lane lines, maps them into a birds-eye perspective, fits a robust polynomial to track turns, and projects the results back onto the original driving view.

---

## 📺 Project Demo
The complete final output video demonstrating the performance of the lane-tracking pipeline can be found here:
* **YouTube Link:** [Watch the Lane Detection Video](https://youtu.be/p9m7oK0R3NU)

---

## 🛠️ Required Pipeline & Features

The pipeline processes each video frame independently through the following algorithmic steps:

1. **Homography & Perspective Warp:** Manually determines a region of interest trapezoid on a straight section of the road to compute a homography matrix ($H$), transforming the camera frame into a parallel top-down (Bird's-Eye View) perspective.
2. **Image Preprocessing:** * **Denoising:** Gaussian/Bilateral blurring to clear sensor pixel artifacts.
   * **Edge Detection:** Extracts strong gradients using Sobel or Canny operators.
   * **Region of Interest (ROI):** Limits the search field to mask out peripheral trees, sky, or adjacent guardrails.
3. **Lane Candidate Detection:** Utilizes the Hough Line Transform on the binary edge image to find line segments indicating road lines.
4. **Polynomial Curve Fitting:** Separates coordinates into left/right line profiles and fits a 2nd-degree polynomial ($Ax^2 + Bx + C$) to smoothly map curved roads.
5. **Curvature & Vehicle Offset Calculations:** Computes the mathematical radius of curvature to predict upcoming roadway turns along with estimating the vehicle's offset from the center of the lane.
6. **Backprojection Overlay:** Colors the inside of the identified lane driving zone as a filled mesh and re-warps it back into the original perspective using $H^{-1}$.

---

## 💻 Repository Structure

```text
├── lane-detection.ipynb     # Complete Google Colab / Jupyter notebook containing implementation
├── Output.mp4               # Demonstration Video
└── README.md                # Project information and overview
```

---

## 🚀 Dependencies & Installation
To run this notebook locally or in a Python environment, you will need the following dependencies installed:

```bash
pip install opencv-python numpy matplotlib
```

---

## Execution
Clone this repository:

```bash
git clone [https://github.com/pranavkolii/lane-detection-using-CV.git](https://github.com/pranavkolii/lane-detection-using-CV.git)
```

Place the video file (Output.mp4) into the workspace directory.


Launch the runtime notebook environment:

```bash
jupyter notebook lane_detection.ipynb
```
