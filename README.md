# 🎗️ Breast Cancer Prediction with Logistic Regression

This project applies **Logistic Regression** to classify whether a tumor is **malignant** or **benign** based on features extracted from digitized images of breast mass samples.  

---

## 📂 Project Structure

├── breast_canser.py # Main script (preprocessing, training, evaluation)
├── data.csv # Dataset (breast cancer data)
├── requirements.txt # Dependencies
└── README.md # Project documentation
---

## ⚙️ Requirements

Install dependencies using:

```bash

pip install -r requirements.txt

🚀 How to Run

Clone the repository:

git clone https://github.com/omarfoud/breast-cancer-prediction.git

cd breast-cancer-prediction

Run the script:

python breast_canser.py

Output:

Console prints:

Accuracy score on test set

🔬 Approach

Dataset: Breast Cancer Wisconsin (Diagnostic) Dataset

Features:

30 numeric features describing characteristics of cell nuclei (e.g., radius mean, texture mean, perimeter mean)

Target:

diagnosis (M → Malignant, B → Benign)

Steps:

Dropped unnecessary columns (id, Unnamed: 32)

Split into training & test sets

Trained Logistic Regression model

Evaluated with accuracy score

📊 Example Output
Accuracy: 0.94

(Accuracy may vary depending on train-test split.)

📌 Dataset

The dataset (data.csv) contains 30 features for each sample, plus the diagnosis label:

M → Malignant

B → Benign

🤝 Contribution

Contributions are welcome! Open an issue or submit a pull request to improve the project.