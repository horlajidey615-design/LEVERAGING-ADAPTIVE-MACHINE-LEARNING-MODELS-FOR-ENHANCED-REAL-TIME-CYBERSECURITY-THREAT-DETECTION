# LEVERAGING-ADAPTIVE-MACHINE-LEARNING-MODELS-FOR-ENHANCED-REAL-TIME-CYBERSECURITY-THREAT-DETECTION
# Machine Learning-Based Intrusion Detection System

A machine learning system for real-time cybersecurity threat detection, built on the **NSL-KDD** dataset. The project covers the full pipeline from raw network traffic data to trained, evaluated classification models capable of distinguishing normal traffic from intrusions.

## Overview

Network intrusion detection is a core cybersecurity problem: identifying malicious or abnormal traffic in real time before it causes damage. This project applies supervised machine learning to the NSL-KDD dataset — a widely used benchmark dataset for intrusion detection research — to classify network connections as normal or as one of several attack types.

## Dataset

- **Source:** NSL-KDD (an improved version of the KDD Cup 1999 dataset, addressing redundancy issues in the original)
- **Content:** Network connection records labeled as normal or as belonging to a specific attack category (e.g. DoS, probe, R2L, U2R)

## Approach

1. **Data Preprocessing**
   - Cleaned and prepared raw network traffic records
   - Encoded categorical features (e.g. protocol type, service, flag)
   - Scaled/normalized numerical features for model compatibility

2. **Feature Engineering**
   - Selected and engineered features relevant to distinguishing normal vs. malicious traffic
   - Reduced dimensionality where appropriate to improve model efficiency

3. **Model Training & Evaluation**
   Trained and compared four classification algorithms:
   - Random Forest
   - K-Nearest Neighbors (KNN)
   - Decision Tree
   - Logistic Regression

4. **Evaluation Metrics**
   - Accuracy, precision, recall, and F1-score used to compare model performance
   - Best-performing model achieved **up to 99% detection accuracy**

## Results

| Model               | Accuracy |
|---------------------|----------|
| Random Forest        | Up to 99% |
| K-Nearest Neighbors   | Up to 99% |
| Decision Tree         | Up to 97% |
| Logistic Regression   | Up to 96% |

*(Fill in the table above with your actual per-model results — this table is exactly what a recruiter or reviewer will look at first.)*

## Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn
- **Environment:** Jupyter Notebook *(update if different)*

## How to Run

```bash
# Clone the repository
git clone https://github.com/horlajidey615-design/<repo-name>.git
cd <repo-name>

# Install dependencies
pip install -r requirements.txt

# Run the notebook or script
jupyter notebook intrusion_detection.ipynb
```

*(Update the commands above to match your actual file names and setup.)*

## Key Takeaways

- Demonstrates an end-to-end ML workflow: data preprocessing → feature engineering → model training → evaluation
- Compares multiple algorithms rather than relying on a single model, showing a methodical approach to model selection
- Applies machine learning to a real, practical cybersecurity problem

## Future Improvements

- Test additional models (e.g. XGBoost, neural networks)
- Deploy as a real-time detection pipeline
- Add a simple dashboard to visualize live predictions

---

**Author:** Ibraheem Habeeb Olajide
**Contact:** Horlajidey615@gmail.com | [LinkedIn](https://www.linkedin.com/in/ibraheem-habeeb-olajide-b7a34528a)
