# Lab01 - Introduction to Neural Networks with TensorFlow/Keras

This lab introduces the fundamentals of building and training neural networks using TensorFlow and Keras. Students learn the complete workflow from data loading to model training and evaluation.

## Dataset

- **File**: `salary_dataset.csv`
- **Location**: Expected at `../Data/salary_dataset.csv` (relative to notebook)
- **Size**: 30 samples, 2 columns
- **Features**:
  - `YearsExperience` (float): Years of work experience
  - `Salary` (float): Salary in dollars

## Lab Contents

### 1. Data Loading and Exploration
- Loading CSV data with pandas
- Examining data structure, types, and statistics
- Using `head()`, `sample()`, `info()`, and `describe()` methods

### 2. Feature Extraction
- Separating features (X) and target (y) using pandas `.iloc`
- Converting to numpy arrays for model input

### 3. Train/Test Splitting
- Splitting data 80% training, 20% testing
- Using sklearn's `train_test_split`

### 4. Data Scaling
- **StandardScaler**: Normalizes features to mean=0, std=1
- Other scalers covered: MinMaxScaler, RobustScaler

### 5. Building Neural Network Model
- Sequential model with Dense layers
- Input layer: `Input(shape=[1])`
- Output layer: `Dense(units=1, activation='linear')`

### 6. Model Training
- Compiling with Adam optimizer and MSE loss
- Training for 100 epochs with validation
- Monitoring training history (loss and MAE)

### 7. Visualization
- Plotting training and validation loss over epochs
- Plotting training and validation MAE over epochs

## Requirements

```
numpy
pandas
matplotlib
tensorflow
keras
scikit-learn
```

## Running the Lab

Open `notebook_Lab01.ipynb` in Jupyter and run cells sequentially.

## Learning Outcomes

- Understand the complete ML pipeline workflow
- Learn to preprocess and scale data
- Build a simple linear regression model with Keras
- Train and evaluate neural network models
- Visualize training progress