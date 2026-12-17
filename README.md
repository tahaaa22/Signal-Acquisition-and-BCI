# eye_detection_app

This document represents an initial exploration of EEG data classification for eye state detection using AutoML frameworks. The primary objective is to assess the performance of these platforms in their default configurations, with no prior manipulation of the dataset or manual feature engineering. By doing so, this study aims to establish a baseline understanding of the inherent capabilities of AutoML tools when applied to raw data.  

The dataset used consists of EEG signals captured with the Emotiv EEG Neuroheadset and manually labeled to differentiate between eye-open and eye-closed states. The AutoML platforms were set up with minimal user intervention, relying on their automated capabilities for tasks such as feature selection, hyperparameter optimization, and model evaluation.  

Key performance metrics, including AUC, accuracy, F1-score, and precision, were analyzed to measure the models' effectiveness. Additionally, the study provides insights into the strengths and limitations of these tools when applied to real-world physiological data. The findings serve as a foundation for future iterations, where data preprocessing and advanced techniques can be introduced to enhance model performance.

### Project Objectives

1. Evaluate the performance of AutoML tools (H2O AutoML, AutoGluon, etc.) in classifying eye states (open/closed) using EEG signals.  
2. Analyze the behavior of models generated without advanced preprocessing or manual feature engineering.  
3. Establish a baseline for identifying future improvement opportunities through data manipulation or parameter tuning.  

## Features

- Visualizes EEG classification results from an Excel file (`autogluon_results.xlsx`)
- Cross-platform support: Android, iOS, Windows, Linux, macOS, and Web
- Built with Flutter and Dart

## Project Structure

```
eye_detection_app/
  ├── lib/
  │   └── main.dart                # Main Flutter app code
  ├── app.dart                     # (Duplicate of main.dart)
  ├── android/                     # Android platform code
  ├── ios/                         # iOS platform code
  ├── linux/                       # Linux platform code
  ├── macos/                       # macOS platform code
  ├── web/                         # Web platform code
  ├── windows/                     # Windows platform code
  ├── pubspec.yaml                 # Flutter dependencies
  └── README.md                    # This file
autogluon_results.xlsx             # EEG classification results
EEG.arff                           # EEG dataset
eeg_eye_state_classifier.ipynb      # EEG classifier notebook
signal_classfication.ipynb          # Signal classification notebook
```

## Getting Started

### Prerequisites

- [Flutter SDK](https://flutter.dev/docs/get-started/install)
- Dart SDK (comes with Flutter)
- Platform-specific requirements (Android Studio, Xcode, etc.)

### Installation

1. **Clone the repository:**
   ```sh
   git clone https://github.com/tahaaa22/Signal-Acquisition-and-BCI
   cd eye_detection_app
   ```

2. **Install dependencies:**
   ```sh
   flutter pub get
   ```

3. **Add the EEG results file:**
   - Place `autogluon_results.xlsx` in the project root.

### Running the App

- **Android/iOS:**
  ```sh
  flutter run
  ```

- **Windows/Linux/macOS:**
  ```sh
  flutter run -d windows   # or linux, macos
  ```

- **Web:**
  ```sh
  flutter run -d chrome
  ```

## Usage

- The app reads `autogluon_results.xlsx` and displays the results in a table.
- Modify or update the Excel file to visualize new results.

## Notebooks & Python Analysis

```bash
pip install -r requirements.txt
jupyter notebook eeg_eye_state_classifier.ipynb
```

- `eeg_eye_state_classifier.ipynb`: Jupyter notebook for EEG eye state classification.
- `signal_classfication.ipynb`: Signal preprocessing and classification notebook.

## License

Released under the [MIT License](LICENSE).

