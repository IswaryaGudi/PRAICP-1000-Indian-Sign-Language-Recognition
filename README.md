# PRAICP-1000: Indian Sign Language Recognition (IndiSignLang)

## Project Overview

Indian Sign Language (ISL) plays an important role in communication for people who are deaf or hard of hearing. This project aims to develop a deep learning-based image classification system that recognises 24 static Indian Sign Language signs from hand images.

The project uses Convolutional Neural Networks (CNNs) and computer vision techniques to detect and classify hand signs.

## Project Objectives

- Perform image preprocessing and exploratory data analysis.
- Detect and isolate hands from input images.
- Remove background information to focus on hand shapes.
- Build and compare multiple CNN architectures.
- Perform hyperparameter tuning to improve model performance.
- Evaluate the model using classification metrics.
- Predict signs from new hand images.

## Dataset Information

- **Dataset:** IndiSignLang
- **Source:** DataMites Capstone Project Dataset
- **Number of classes:** 24
- **Total images:** 4,972
- **Image format:** RGB JPEG
- **Classification type:** Multiclass image classification

The dataset contains static hand signs representing 24 letters of the alphabet. J and Z are excluded because they typically require movement.

## Technologies Used

- Python
- TensorFlow and Keras
- OpenCV
- MediaPipe
- Scikit-learn
- Keras Tuner
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Google Colab

## Project Workflow

1. Dataset collection and loading
2. Exploratory Data Analysis (EDA)
3. Image preprocessing
4. Hand detection using MediaPipe
5. Background removal and hand isolation
6. Image resizing and normalisation
7. Training, validation and test splitting
8. Data augmentation and class weighting
9. CNN architecture comparison
10. Hyperparameter tuning using Random Search
11. Model evaluation and comparison
12. Hand-landmark-based SVM comparison
13. Confidence calibration and unknown-sign rejection experiments
14. Prediction on new images
15. Model saving and validation

## Image Preprocessing

The following techniques were applied:

- Hand detection using MediaPipe Hands.
- Detection of 21 hand landmarks.
- Background removal using hand masks.
- Square cropping around the detected hand.
- Grayscale conversion.
- Contrast normalisation.
- Resizing images to 128 × 128 pixels.
- Pixel normalisation to the range 0–1.

These steps help the model focus on hand shape rather than background variations.

## Model Development

Multiple CNN architectures were developed and compared using different random seeds.

Hyperparameter tuning was performed using Keras Tuner Random Search.

A Support Vector Machine (SVM) using 21 hand landmarks was also implemented to compare geometric hand-shape recognition against CNN-based image classification.

## Model Performance

The selected Final Tuned CNN achieved the following results:

| Evaluation Metric | Score |
|---|---:|
| Test Accuracy | 91.11% |
| Macro Precision | 88.89% |
| Macro Recall | 89.06% |
| Macro F1-score | 87.99% |
| End-to-End Accuracy | 88.12% |

The end-to-end accuracy includes images where hand detection failed.

### Additional Evaluation

- Five CNN architectures were compared.
- Three random seeds were used for architecture comparison.
- 24 hyperparameter tuning trials were conducted.
- Confusion matrix and classification report were generated.
- Hand-landmark SVM achieved 93.05% accuracy on detected test images.
- Background-only probe accuracy decreased from 74.2% on raw images to 8.8% on cleaned images.

## Confidence Calibration and OOD Detection

Temperature scaling and confidence-based rejection were investigated to evaluate prediction reliability.

The model achieved 99.03% accuracy among accepted test predictions at an 83.4% prediction coverage on detected test images.

However, temperature scaling did not improve calibration in this experiment, and random noise was incorrectly accepted as a known sign in the OOD experiment. Therefore, unknown-input rejection requires further improvement.

## Limitations

- The model currently supports 24 static sign classes.
- Signs requiring movement, such as J and Z, are not included.
- Hand detection failures can affect end-to-end performance.
- Some visually similar signs are difficult to distinguish.
- Independent evaluation with new signers has not yet been performed.
- Generalisation to completely new recording environments requires further validation.
- OOD detection is not yet reliable for every unknown input.

## Future Enhancements

- Collect images from new signers and diverse backgrounds.
- Improve recognition of visually similar signs.
- Explore pretrained CNN architectures and transfer learning.
- Improve confidence calibration and unknown-sign detection.
- Develop a real-time webcam-based recognition application.
- Extend the system to dynamic and two-handed sign recognition.

## Saved Model Files

The project saves the following model artifacts:

- `IndiSignLang_CNN_Model.keras` – trained CNN model.
- `IndiSignLang_class_names.json` – class-name mapping.
- `IndiSignLang_pipeline_config.json` – preprocessing and prediction configuration.

## How to Run the Project

1. Open the Jupyter Notebook in Google Colab.
2. Install the required dependencies:

```python
!pip install -q keras-tuner tqdm mediapipe
```

3. Run the notebook cells in sequence.
4. Download and extract the dataset using the notebook's dataset-loading section.
5. Execute preprocessing, model training and evaluation.
6. Use the prediction section to test a new hand image.

## Project Structure

```text
PRAICP-1000-Indian-Sign-Language/
│
├── README.md
├── PRAICP_1000_Indian_Sign_Language.ipynb
├── IndiSignLang_CNN_Model.keras
├── IndiSignLang_class_names.json
└── IndiSignLang_pipeline_config.json
```

*Note: The saved model and configuration files should be added to the repository only if they are available and within GitHub's file-size limits.*

## Conclusion

This project demonstrates an end-to-end deep learning pipeline for Indian Sign Language recognition using computer vision and CNN-based classification.

The Final Tuned CNN achieved 91.11% test accuracy. Image preprocessing, hand detection, background removal, model comparison and hyperparameter tuning contributed to building the recognition pipeline.

The project provides a foundation for developing assistive communication applications, with further validation and improvements required before real-world deployment.

---

**Project Code:** PRAICP-1000  
**Project Name:** IndiSignLang – Indian Sign Language Recognition  
**Project Type:** Artificial Intelligence Capstone Project  
**Developed by:** Iswarya Gudi  
**Platform:** Google Colab
