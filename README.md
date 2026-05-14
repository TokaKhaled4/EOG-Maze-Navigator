# EyeMaze-Control

An eye-controlled maze game built using Electrooculography (EOG) signals, signal processing, and machine learning techniques to create an accessible human-computer interaction experience.

## Overview

This project demonstrates how EOG (Electrooculography) signals can be used to control a maze game using only eye movements.

The system detects:
- Left movement
- Right movement
- Up movement
- Down movement
- Blink actions

These signals are processed, classified, and translated into real-time game controls.

The project aims to highlight the potential of EOG-based interfaces for accessibility and entertainment applications.

---

## Signal Processing Pipeline

### 1. Data Preprocessing
Raw EOG signals are cleaned using a Butterworth Bandpass Filter.

Filter range:
- Low cut: 0.5 Hz
- High cut: 20 Hz

This removes:
- Drift noise
- High-frequency interference
- Unwanted signal artifacts

---

### 2. Feature Extraction
Wavelet Transform techniques are used to extract meaningful signal features from the EOG data.

These features help distinguish different eye movements.

---

### 3. Classification
Machine learning classifiers are trained on extracted features to recognize eye movement directions and blink events.

---

## Gameplay

The maze player can be controlled entirely using eye movements:
- Look Left → Move Left
- Look Right → Move Right
- Look Up → Move Up
- Look Down → Move Down
- Blink → Special action / select
