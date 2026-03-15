# Introduction to Machine Learning: Video Analysis & Processing

This repository contains the implementation of the first assignment for the Introduction to Machine Learning course at IIT Delhi. It explores fundamental unsupervised learning techniques applied to video processing and computer vision tasks.

## Project Structure
The project is implemented in a Jupyter Notebook (`Assignment_1_Combined.ipynb`) and is divided into three main logical parts:

### Part 1: Video Summarization (PCA & K-Means)
This part aims to generate a concise summary of a video by extracting the most representative "key frames".
- **Dimensionality Reduction**: Implements Principle Component Analysis (PCA) from scratch (using SVD) to identify frames with the highest variance.
- **Clustering**: Implements the K-Means clustering algorithm from scratch to group similar frames and select the centroids as representative key frames.
- **Output**: Combines the selected frames from both PCA and K-Means to formulate a condensed `summarized_video.avi`.

### Part 2: Background & Foreground Subtraction (GMM)
This section implements a robust Background Subtraction algorithm to detect moving objects in a video sequence.
- **Algorithm**: Implements a Gaussian Mixture Model (GMM) from scratch to model the background for every individual pixel in the video over time.
- **Parameters**: Utilizes $K=3$ Gaussian components, a learning rate $\alpha=0.01$, and a background threshold $T=0.6$.
- **Outputs**: 
  - `out_fg_3g_400.mp4` (Isolated Foreground/Moving objects)
  - `out_bg_3g_400.mp4` (Isolated Static Background model)

### Part 3: Foreground Subtraction on Summarized Video
Applies the precise GMM-based foreground and background subtraction algorithms developed in Part 2, but adjusted to run exclusively on the `summarized_video.avi` generated in Part 1.
- **Outputs**: 
  - `out_sum_fg_3g_400.mp4` 
  - `out_sum_bg_3g_400.mp4`

## Dependencies
- `numpy` (for matrix operations and custom algorithm builds)
- `opencv-python` (cv2) (for video IO and frame manipulation)
- `scikit-learn` (reference implementations)

## About the Author
Developed by Dhruv in his second semester at IIT Delhi (2025).
