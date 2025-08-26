# 🌸 Iris Flower Classification (Random Forest + Pipeline + GridSearchCV)

This project uses the **Iris dataset** to classify flowers into species.

---

## 📌 Project Overview
- **Dataset**: Iris (from `sklearn.datasets.load_iris`)
- **Goal**: Classify iris flowers into:
  - Setosa
  - Versicolor
  - Virginica
- **Model**: RandomForestClassifier  
- **Pipeline**: StandardScaler + RandomForestClassifier  
- **Hyperparameter Tuning**: GridSearchCV

---

## ⚙️ Steps
1. Load dataset  
2. Preprocess with StandardScaler  
3. Build Pipeline with scaling + Random Forest  
4. Tune hyperparameters with GridSearchCV  
5. Evaluate accuracy and visualize residuals & feature importance  

---

## ▶️ Usage
Run the project script:
```bash
python iris_rfc_pipeline.py
```

---

## 📊 Expected Results
- Accuracy typically 95–97% on test data.

- GridSearchCV finds best hyperparameters for the Random Forest model.

---

## 📜 License
MIT License

---

<p align="center">
  <a href="https://github.com/PypCoder" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-PypCoder-181717?style=for-the-badge&logo=github&logoColor=white" alt="PypCoder GitHub"/>
  </a>
</p>