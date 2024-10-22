# AI-Powered Character Animation Addon - Wiki

Welcome to the **AI-Powered Character Animation Addon** wiki! This documentation will guide you through the structure and functionality of the codebase, giving you an overview of each file and folder in the repository, as well as instructions on how to contribute effectively.

---

## Table of Contents

1. [File System Structure](#file-system-structure)
2. [Code Overview](#code-overview)
   - [addon_operators](#addon_operators)
   - [utilfunc](#utilfunc)
   - [data](#data)
   - [models](#models)
   - [config.py](#configpy)
3. [Key Components](#key-components)
4. [How to Contribute](#how-to-contribute)

---

## File System Structure

Here's the breakdown of the repository's folder and file structure:

```
├── addon_operators/
│   ├── animation_operators.py  # Contains operators related to animation
│   ├── model_operators.py      # Operators for loading AI models
│   ├── webcam_operators.py     # Operators for webcam-based animations
│
├── utilfunc/
│   ├── utils.py                # Utility functions for keypoint normalization, rig updates, etc.
│
├── data/
│   ├── json_coordinates_for_blender/  # Directory to store JSON files with keypoints
│   ├── raw/                      # Directory to store raw video input files
│   ├── processed/                # Directory to store processed keypoint files
│   ├── collect_data.py           # Script for collecting data using webcam or other inputs
│   ├── preprocess_data.py        # Preprocessing scripts for cleaning and preparing data
│
├── models/
│   ├── saved_models/             # Directory to store pre-trained AI models (e.g., action_model.keras)
│   ├── train_model.py            # Script for training the AI models with new data
│
├── config.py                     # Central configuration file to manage paths and settings
├── README.md                     # Project description, goals, and installation instructions
└── LICENSE                       # License for the project (MIT)
```

---

## Code Overview

### addon_operators

This directory contains the main Blender operators used to interact with the addon, focusing on AI model-driven character animation, real-time webcam animation, and model loading.

- **animation_operators.py**:
   - This file defines the core `AI_OT_AnimateCharacter` operator, responsible for using pre-trained AI models to animate a character rig. It interpolates predictions from the model and applies them to the selected rig.

- **model_operators.py**:
   - This file contains the `AI_OT_LoadModel` operator, which loads the AI model from the specified path and stores it globally to be accessed by other operators.

- **webcam_operators.py**:
   - Contains the `AI_OT_WebcamAnimate` operator, which allows animating the rig in real-time using webcam input. It captures live hand movements via MediaPipe and applies them to the rig. Keypoints are exported to `.json` for future model training.

### utilfunc

This folder contains the core utility functions used throughout the project. All heavy calculations related to keypoint normalization, rig updates, and bone manipulations are handled here.

- **utils.py**:
   - Contains key utility functions:
     - `calculate_arm_length()`: Ensures the rig’s arm length remains constant when animating with new keypoints.
     - `normalize_keypoints()`: Converts raw model predictions to a format suitable for Blender, enforcing visibility constraints.
     - `update_rig_with_model_keypoints()`: Updates the character rig with the model’s predicted keypoints, ensuring transformations are applied correctly.
     - `update_rig_with_landmarks()`: Updates the rig using landmarks detected by MediaPipe in real-time, preserving proportions and arm length.

### data

This folder holds the data collection and preprocessing logic necessary for capturing new datasets and processing them for model training.

- **json_coordinates_for_blender/**:
   - This directory stores exported keypoint data in `.json` format. These can be used for future training of AI models.

- **collect_data.py**:
   - This script captures data from a webcam (via MediaPipe) and exports the keypoints as `.json` files. The keypoints can later be used to train or fine-tune the AI models.

- **preprocess_data.py**:
   - A utility script to preprocess raw data, transforming it into a usable format for training models. It handles data cleaning, transformation, and formatting for consistency.

### models

This folder holds the AI models and scripts for training them. The models are used to generate realistic character hand animations.

- **saved_models/**:
   - Stores pre-trained AI models in `.keras` format. For example, `action_model.keras` is the default model used for predicting character poses.
   
- **train_model.py**:
   - This script defines the model architecture and the training process. It uses the processed data to train models capable of predicting realistic hand movements based on captured keypoints.

### config.py

This file is the central configuration for the project. It defines all paths, settings, and constants used across different parts of the project. If you want to change file paths (e.g., where data is saved or loaded), this is the file to update.

Example:
```python
class Config:
    def __init__(self):
        self.base_path = os.path.dirname(os.path.abspath(__file__))
        self.raw_data_path = os.path.join(self.base_path, 'data', 'raw', 'videos')
        self.processed_data_path = os.path.join(self.base_path, 'data', 'processed', 'keypoints')
        self.model_path = os.path.join(self.base_path, 'models', 'saved_models', 'action_model.keras')
        self.log_path = os.path.join(self.base_path, 'logs', 'app.log')
```

---

## Key Components

### AI Model

The AI model, saved as `action_model.keras`, is the heart of the animation process. It takes input in the form of hand or body keypoints (e.g., 30 frames of 18 keypoints) and predicts new keypoints for character animation. The model can be trained or fine-tuned using custom datasets.

- The model is primarily designed for predicting hand movements, but it can be extended to full-body animations in future iterations.

### Real-Time Animation with Webcam

The webcam integration uses MediaPipe to detect hand landmarks in real-time. The `AI_OT_WebcamAnimate` operator captures the movement from a webcam and applies it to the rig using pre-defined bone mappings.

- Keypoints detected via webcam can also be saved to `.json` format for future training purposes, making it easy to create personalized datasets.

### Blender Rig Integration

The rig is controlled via a set of specific bones (e.g., `hand_ik.L`, `forearm_tweak.L`, etc.). These bones are updated using either the AI model predictions or real-time webcam input. The utility functions ensure that bone lengths are preserved and transformations are correctly applied without breaking the rig.

---

## How to Contribute

### Fork the Repository

Please fork the repository on GitHub before contributing. Make changes to the fork, then submit a pull request for review. **Do not directly commit to the main branch.**

### Adding Features

Feel free to add new features such as:
- **New AI Models**: Train models for full-body animation, facial expressions, or other motions.
- **Improved Animation**: Enhance the accuracy or add support for more complex animations.
- **UI Enhancements**: Improve the add-on interface for better usability.

### Pull Requests

1. Fork the repository.
2. Create a new feature branch.
3. Submit your pull request with a detailed explanation of your changes.

### Issues

If you encounter any issues or bugs, feel free to report them through the GitHub issues section. Contributions that resolve existing issues are highly appreciated!

---

This project is licensed under the MIT License. See the `LICENSE` file for more details.

Thank you for contributing to this AI-Powered Character Animation Addon!