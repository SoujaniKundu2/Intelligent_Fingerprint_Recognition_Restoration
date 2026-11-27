# Intelligent Fingerprint Recognition and Restoration System

**Name:** Soujani Kundu  
**Student Code:** BWU/BCA/23/666  
**Section:** E  

---

## Project Overview

A biometric authentication and image restoration system built in Python and OpenCV (Google Colab) that restores smudged or partial fingerprint impressions, enhances ridge patterns, extracts minutiae features, and performs 1-to-N identity verification against a stored template database.

### Objective

Build a biometric system that restores smudged or partial fingerprint images, enhances ridge patterns, and matches them against a stored database for identity verification.

---

## Key Features

1. **Smudged & Partial Print Restoration**
   - Simulates real-world degradation (central Gaussian smudge and corner occlusion) for testing.
   - Removes salt-and-pepper noise using a `3x3` Median filter.
   - Detects washed-out smudge regions via thresholding and morphological opening, then reconstructs missing areas using **Telea inpainting** (`cv2.inpaint`).
   - Normalizes local contrast using **CLAHE** (Contrast Limited Adaptive Histogram Equalization).

2. **Gabor Ridge Enhancement**
   - Applies an 8-orientation **Gabor filter bank** to amplify ridge-valley clarity and suppress background noise.

3. **Skeletonization & Minutiae Extraction**
   - Converts enhanced ridges into a binary mask via Gaussian adaptive thresholding and thins them into a 1-pixel-wide skeleton using `skimage.morphology.skeletonize`.
   - Computes the Crossing Number (CN) across skeleton pixels to detect **ridge endings** (`CN == 1`) and **bifurcations** (`CN == 3`).

4. **Stored Biometric Database Enrollment**
   - Enrolls multiple fingerprint impressions (`ID_100`, `ID_101`, `ID_102`, etc.) by extracting up to 1,500 **ORB** keypoints and binary descriptors per print.
   - Saves enrolled templates to `fingerprint_db/enrolled_templates.pkl`.

5. **1-to-N Identity Verification**
   - Matches any incoming query print against all enrolled templates using `cv2.BFMatcher(cv2.NORM_HAMMING)` with **Lowe's ratio test** (`0.75`).
   - Ranks the top matches by normalized similarity score (`0%–100%`) and applies a `VERIFICATION_THRESHOLD` (default: `15.0%`) to output **`STATUS: VERIFIED`** or **`STATUS: REJECTED
