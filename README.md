

# Predicting Silent Academic Burnout Patterns Using Student Lifestyle Data

## **Project Overview**

Academic burnout is a growing concern among university students, often remaining **silent and undetected** until it significantly affects academic performance or mental wellbeing. This project uses **machine learning** to predict silent academic burnout based on student lifestyle and academic data.

A **Logistic Regression model** predicts burnout risk and probability using features like **study hours, sleep duration, stress level, GPA, and extracurricular activities**. A **Streamlit web application** provides a user-friendly interface for real-time predictions and insights, supporting early intervention.

---

## **Objectives**

* Analyze student lifestyle and academic data to identify burnout patterns
* Develop a machine learning model to predict **silent burnout risk**
* Estimate burnout probability (%) for individual students
* Implement a **web-based system** for burnout detection
* Support early awareness and intervention for at-risk students

---

## **Dataset**

* **Records:** 2000 student records
* **Features:** Study hours, sleep hours, stress level, GPA, extracurricular activity hours, and burnout label (Low/High)
* **Preprocessing:** Duplicate removal, categorical encoding, feature engineering, and scaling

---

## **Machine Learning Task**

* **Type:** Binary classification

* **Classes:**

  * Low Burnout Risk (0)
  * High Burnout Risk (1)

* **Algorithm:** Logistic Regression

  * Chosen for interpretability, reliability, and probability estimation

---

## **Key Features of the System**

* Predict **burnout risk classification** (Low/High)
* Calculate **burnout probability (%)**
* Provide **supportive insights** for stress management
* Streamlit-based **interactive web interface** for easy use

---

## **Evaluation**

* **Metrics Used:** Accuracy, Precision, Recall, F1-Score, Confusion Matrix
* Model demonstrates **strong recall** to minimize false negatives, ensuring at-risk students are identified

---

## **Insights**

* **Stress level, sleep duration, and study hours** are the most influential predictors
* Students with **high stress, reduced sleep, or excessive study hours** are at higher risk
* Findings align with real-world academic burnout research

---

## **Future Work**

* Integrate validated **psychological burnout surveys** for better accuracy
* Apply **time-series analysis** to monitor burnout trends over semesters
* Deploy within university **student support platforms**
* Explore **ensemble models** like Random Forest for improved prediction

---

## **Technologies Used**

* **Python** – Programming language
* **Pandas, NumPy** – Data analysis
* **Scikit-learn** – Machine learning
* **Matplotlib & Seaborn** – Data visualization
* **Streamlit** – Web application for real-time predictions

---

## **Impact**

This project enables **early detection of silent academic burnout**, providing students and educational institutions with actionable insights to improve student wellbeing and academic success.
