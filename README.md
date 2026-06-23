# Automatic Color Scheme Extraction for Movies

Python · OpenCV · Scikit-learn · K-Means · MATLAB

## Problem
Manually identifying dominant color palettes across thousands 
of movie frames is time-consuming and inconsistent.

## Approach
Built an automated pipeline using K-Means clustering for palette 
extraction and KNN for genre classification from dominant RGB values.

## Results
- 90%+ palette consistency across extracted frames
- 87% genre classification accuracy
- Processed ~1,000 frames per movie in 3-4 seconds per scene
- Palette stability improved 25% between consecutive scenes

## Modules
- Shot Boundary Detection (SBD)
- Base Palette Extraction (BPE)  
- Color Scheme Merging (CSM)

## Stack
Python, OpenCV, Scikit-learn, K-Means, KNN, MATLAB
