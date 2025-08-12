# Medicinal Leaves Classification using Machine Learning

This project implements a machine learning system for classifying medicinal leaves using computer vision and various machine learning algorithms. The system extracts both shape and texture features from leaf images and uses multiple classification algorithms to identify different types of medicinal plants.

## 🍃 Project Overview

The project focuses on classifying medicinal leaves using image processing and machine learning techniques. It includes:

- **Image Preprocessing**: Resizing, grayscale conversion, histogram equalization, and morphological operations
- **Feature Extraction**: Shape features (area, perimeter, aspect ratio) and texture features (GLCM properties)
- **Machine Learning Models**: Random Forest, AdaBoost, and SVM classifiers
- **Model Evaluation**: Performance metrics and comparison across different algorithms

## 📁 Project Structure

```
├── README.md                           # Project documentation
├── features.csv                        # Extracted features dataset
├── labels.npy                          # Labels for the dataset
├── shape_features.npy                  # Shape features array
├── shape_features1.npy                 # Additional shape features
├── texture_features.npy                # Texture features array
├── texture_features1.npy               # Additional texture features
├── AdaBoost.ipynb                      # AdaBoost classifier implementation
├── Updated AdaBoost.ipynb              # Enhanced AdaBoost implementation
├── Random Forest.ipynb                 # Random Forest classifier
├── Updated Random Forest.ipynb         # Enhanced Random Forest implementation
├── Random Forest & AdaBoost.ipynb      # Combined Random Forest and AdaBoost
├── Using Random Forest.ipynb           # Random Forest usage examples
├── using SVM.ipynb                     # Support Vector Machine implementation
└── Update UI.ipynb                     # User interface updates
```

## 🚀 Features

### Image Processing
- **Resizing**: Images are resized to 256x256 pixels for consistency
- **Grayscale Conversion**: RGB images converted to grayscale for feature extraction
- **Histogram Equalization**: CLAHE (Contrast Limited Adaptive Histogram Equalization) for better contrast
- **Segmentation**: Otsu's thresholding for leaf-background separation
- **Morphological Operations**: Noise removal and edge smoothing

### Feature Extraction
- **Shape Features**:
  - Area of the leaf contour
  - Perimeter of the leaf contour
  - Aspect ratio (width/height)
- **Texture Features**:
  - Gray Level Co-occurrence Matrix (GLCM) properties
  - Homogeneity measures

### Machine Learning Models
1. **Random Forest Classifier**
   - Ensemble learning method
   - Handles both shape and texture features
   - Robust to overfitting

2. **AdaBoost Classifier**
   - Adaptive Boosting algorithm
   - Sequential learning with focus on difficult samples
   - High accuracy with proper tuning

3. **Support Vector Machine (SVM)**
   - Kernel-based classification
   - Effective for high-dimensional feature spaces
   - Good generalization capability

## 📊 Dataset

The dataset contains images of various medicinal leaves including:
- **Azadirachta Indica (Neem)**: Known for its antibacterial and antiviral properties
- **Basella Alba (Basale)**: Rich in vitamins and minerals
- And other medicinal plant species

### Data Format
- **Features**: 12 extracted features per image
- **Labels**: Plant species names
- **Total Samples**: Multiple samples per species for robust training

## 🛠️ Installation and Setup

### Prerequisites
```bash
pip install numpy pandas scikit-learn opencv-python scikit-image matplotlib seaborn
```

### Required Libraries
- `numpy`: Numerical computations
- `pandas`: Data manipulation
- `scikit-learn`: Machine learning algorithms
- `opencv-python`: Image processing
- `scikit-image`: Advanced image processing
- `matplotlib`: Visualization
- `seaborn`: Statistical visualization

## 📖 Usage

### Running the Notebooks
1. Open any of the Jupyter notebooks in the project
2. Ensure all dependencies are installed
3. Run cells sequentially to:
   - Load and preprocess images
   - Extract features
   - Train machine learning models
   - Evaluate performance

### Example Workflow
```python
# Load features and labels
features = pd.read_csv('features.csv')
labels = np.load('labels.npy')

# Split data for training and testing
X_train, X_test, y_train, y_test = train_test_split(
    features, labels, test_size=0.2, random_state=42
)

# Train Random Forest model
rf_model = RandomForestClassifier(n_estimators=100, random_state=42)
rf_model.fit(X_train, y_train)

# Make predictions
predictions = rf_model.predict(X_test)
```

## 📈 Model Performance

The project includes comprehensive evaluation metrics:
- **Accuracy**: Overall classification accuracy
- **Precision**: True positive rate for each class
- **Recall**: Sensitivity for each class
- **F1-Score**: Harmonic mean of precision and recall
- **Confusion Matrix**: Detailed classification results

## 🔧 Customization

### Adding New Plant Species
1. Add new image folders to the dataset
2. Update the preprocessing pipeline if needed
3. Retrain models with the expanded dataset

### Feature Engineering
- Modify feature extraction functions in the notebooks
- Add new shape or texture features
- Experiment with different image processing techniques

### Model Tuning
- Adjust hyperparameters for each algorithm
- Use GridSearchCV for automated parameter optimization
- Implement cross-validation for robust evaluation

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for:
- Bug fixes
- New features
- Documentation improvements
- Performance optimizations

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Yaswanth Thottempudi**
- GitHub: [@YASWANTHthottempudi](https://github.com/YASWANTHthottempudi)

## 🙏 Acknowledgments

- OpenCV community for image processing tools
- Scikit-learn team for machine learning algorithms
- Scientific Python community for numerical computing libraries

---

**Note**: This project is designed for educational and research purposes. Always verify plant identification with experts before using any medicinal plants.
