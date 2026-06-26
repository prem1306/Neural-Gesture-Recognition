
# Neural Prosthetic Gesture Recognition System

A machine learning system that classifies hand gestures from 
EMG (Electromyography) signals using a Random Forest classifier.

## Applications
- Prosthetic limb control
- Rehabilitation robotics
- Assistive technology for differently-abled individuals

## Dataset
FORS-EMG Dataset (Kaggle)
- 8 EMG signal channels per sample
- Multiple gesture classes (Hand Open, Rest, etc.)
- Multiple subjects

## Feature Engineering
For each of the 8 channels, 4 features are extracted:
- RMS — Root Mean Square (signal strength)
- MAV — Mean Absolute Value (muscle activation)
- Variance — Signal power
- Waveform Length — Signal complexity

Total: 32 features per sample

## Model
- Algorithm: Random Forest Classifier
- Estimators: 600 trees
- Train/Test Split: 80/20 (stratified)
- Accuracy: ~85%

## How to Run
1. Download the FORS-EMG dataset from Kaggle
2. Install dependencies: pip install numpy pandas scipy 
   scikit-learn matplotlib kagglehub
3. Run the notebook: neuro.ipynb

## Results
Best accuracy achieved: 85%
Feature importance analysis performed to identify 
top contributing signal channels.
