# 🎓 College Student Placement Prediction

This project uses Machine Learning to predict whether a college student will be successfully placed in a job, based on their academic and personal factors.

---

## 🎯 Project Goal

The main objective is to build a reliable **classification model** that can determine a student's placement status ('Placed' or 'Not Placed') using key features like **CGPA**, **IQ**, **Internship Experience**, and **Communication Skills**.

---

## 🛠️ Technologies & Libraries

The entire analysis and model training are performed in Python using a Jupyter Notebook.

* **Pandas & Numpy:** For data loading, cleaning, and preprocessing.
* **Scikit-learn (Sklearn):** For implementing and evaluating various Machine Learning models, such as **K-Nearest Neighbors (KNN)**.
* **Matplotlib & Seaborn:** For exploratory data analysis (EDA) and visualization.

---

## 📈 Methodology

The `College Student Placement Dataset.ipynb` notebook follows these steps:

1.  **Data Preprocessing:** Cleaning the data and encoding categorical features like 'Internship Experience' for model readiness.
2.  **Feature Scaling:** Standardizing numerical features to ensure balanced input for the model.
3.  **Model Training:** Testing and training multiple classification algorithms (e.g., KNN, SVM, Logistic Regression).
4.  **Evaluation:** Measuring model performance using metrics like **Accuracy Score** and **Classification Report** to select the best predictor.

---

## 🚀 How to Run

1.  Clone this repository or download the `.ipynb` file.
2.  Open [Jupyter Notebook](https://jupyter.org/install) or [Google Colab](https://colab.research.google.com/) on your system.
3.  Open the `College Student Placement Dataset.ipynb` file and run the cells.