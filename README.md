# Student Score Prediction System

A comprehensive machine learning project demonstrating **regression modeling** with multiple algorithms, **MLflow experiment tracking**, and **DVC data versioning**.

## 📊 Project Overview

This project predicts student scores based on various academic and demographic features using:
- **Linear Regression** - Simple linear fit
- **Polynomial Regression** - Captures non-linear relationships (degrees 2 & 3)
- **Visual Analysis** - Line fitting visualizations and model comparisons

## 🎯 Target Variable

The project converts categorical grades (AA, BA, BB, CB, CC, DC, DD, Fail) into numerical scores:
- **AA**: 95 (Excellent)
- **BA**: 85 (Very Good)
- **BB**: 75 (Good)
- **CB**: 65 (Above Average)
- **CC**: 55 (Average)
- **DC**: 45 (Below Average)
- **DD**: 35 (Poor)
- **Fail**: 25 (Failing)

## 📁 Project Structure

```
Project 1 – Student Score Prediction System/
├── data/
│   ├── Students Performance .csv    # Original dataset
│   └── .gitignore                   # DVC ignore patterns
├── models/                          # Saved model artifacts & plots
├── notebooks/                       # Jupyter notebooks (optional)
├── mlruns/                          # MLflow experiment tracking
├── train_model.py                   # Main training script
├── generate_data.py                 # Synthetic data generator (backup)
├── requirements.txt                 # Python dependencies
├── .dvc_setup.md                    # DVC instructions
└── README.md                        # This file
```

## 🚀 Setup Instructions

### 1. Create Virtual Environment

```powershell
# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\Activate.ps1

# If you get execution policy error, run:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 2. Install Dependencies

```powershell
pip install -r requirements.txt
```

### 3. Train Models

```powershell
python train_model.py
```

This will:
- Load and preprocess the student performance data
- Train **Linear Regression** model
- Train **Polynomial Regression** models (degree 2 & 3)
- Generate visualization plots
- Track experiments with **MLflow**
- Save models and artifacts

## 📈 MLflow Experiment Tracking

MLflow tracks all experiments locally in the `mlruns/` directory.

### View MLflow UI

```powershell
mlflow ui
```

Then open: **http://localhost:5000**

### What MLflow Tracks:
- ✅ Model parameters (degree, features, samples)
- ✅ Performance metrics (RMSE, MAE, R² Score)
- ✅ Model artifacts (saved models)
- ✅ Visualization plots
- ✅ Training/test performance comparison

## 🔄 DVC Data Versioning

DVC (Data Version Control) enables tracking dataset versions like Git tracks code.

### Initialize DVC

```powershell
# Install DVC (already in requirements.txt)
pip install dvc

# Initialize DVC in project
dvc init

# Add data file to DVC tracking
dvc add "data/Students Performance .csv"

# Track DVC metadata in Git
git add "data/Students Performance .csv.dvc" data/.gitignore
git commit -m "Add data to DVC tracking"
```

### DVC Benefits:
- 📦 **Version datasets** like code with Git
- 🔄 **Track data changes** over time
- 👥 **Collaborate on data** with team members
- 💾 **Store large files efficiently** (local or remote)
- 🔁 **Reproduce experiments** with exact data versions

### DVC Workflow Example:

```powershell
# Modify your data
# (Edit Students Performance .csv)

# Update DVC tracking
dvc add "data/Students Performance .csv"

# Commit the changes
git add "data/Students Performance .csv.dvc"
git commit -m "Updated student dataset - added 50 new samples"

# Optional: Push to remote storage
dvc remote add -d storage s3://mybucket/dvcstore
dvc push

# Team members can pull the exact version
dvc pull
```

## 📊 Model Comparison

The project trains and compares three regression models:

| Model | Description | Captures Non-linearity |
|-------|-------------|----------------------|
| **Linear Regression** | Simple linear fit | ❌ No |
| **Polynomial Degree 2** | Quadratic relationships | ✅ Yes |
| **Polynomial Degree 3** | Cubic relationships | ✅ Yes |

### Visualizations Generated:
1. **Actual vs Predicted** scatter plots
2. **Residual plots** for error analysis
3. **Feature importance** (coefficient values)
4. **Model comparison** bar chart

## 📚 Features Used

The model uses 13 features to predict student scores:
- `Student_Age` - Age of student
- `Sex` - Gender
- `High_School_Type` - Type of high school (State/Private/Other)
- `Scholarship` - Scholarship percentage
- `Additional_Work` - Has additional work
- `Sports_activity` - Participates in sports
- `Transportation` - Mode of transportation
- `Weekly_Study_Hours` - Study hours per week
- `Attendance` - Class attendance pattern
- `Reading` - Reading habits
- `Notes` - Takes notes in class
- `Listening_in_Class` - Listening in class
- `Project_work` - Completes project work

## 🎯 Model Performance Metrics

The models are evaluated using:
- **RMSE** (Root Mean Squared Error) - Average prediction error
- **MAE** (Mean Absolute Error) - Absolute average error
- **R² Score** - Proportion of variance explained (0-1, higher is better)

## 🔍 Key Insights

After training, you'll see:
- Which features most strongly influence student scores
- Whether non-linear relationships exist in the data
- Comparative performance of linear vs polynomial models
- Prediction accuracy on unseen test data

## 📝 Notes

- All models are saved in `models/` directory
- Experiment tracking data is in `mlruns/` directory
- Visualizations are automatically generated and saved
- DVC setup instructions are in `.dvc_setup.md`

## 🤝 Contributing

To extend this project:
1. Add more regression algorithms (Ridge, Lasso, ElasticNet)
2. Implement cross-validation
3. Add hyperparameter tuning
4. Create a Jupyter notebook for exploratory analysis
5. Build a prediction API using Flask/FastAPI

## 📄 License

This is an educational project for demonstrating ML concepts.

---

**Happy Learning! 🎓**
