# 📊 Online Exam Proctoring Data Analysis System

## 📌 Overview

This project focuses on analyzing online exam proctoring data to identify suspicious activities such as cheating, impersonation, and abnormal behavior during exams. It simulates real-world datasets and demonstrates data preprocessing and analysis techniques.

---

## 🎯 Objectives

* Create multiple related datasets
* Handle missing and inconsistent data
* Perform data cleaning and transformation
* Establish relationships between datasets
* Analyze proctoring logs for suspicious behavior

---

## 🗂️ Datasets Used

### 1. Students Table

Contains student information:

* student_id
* name
* email
* course

### 2. Exams Table

Contains exam details:

* exam_id
* subject
* date
* duration

### 3. Proctoring Logs Table

Tracks exam activity:

* log_id
* student_id
* exam_id
* timestamp
* event_type
* suspicious_flag

---

## 🔗 Relationships

* Students linked with Logs using `student_id`
* Exams linked with Logs using `exam_id`

---

## 🧹 Data Preprocessing Steps

* Filled missing values (email, date)
* Removed rows with missing timestamps
* Eliminated duplicate records
* Converted data types:

  * duration → numeric
  * date → datetime
  * timestamp → datetime

---

## ⚙️ Technologies Used

* Python
* Pandas
* NumPy

---

## 📈 Key Features

* Multi-table relational dataset
* Real-world data issues simulation
* Data cleaning and preprocessing
* Suspicious activity detection

---

## 🚀 Future Enhancements

* Machine Learning model for cheating detection
* Real-time monitoring dashboard
* Integration with webcam/AI proctoring systems

---

## 📌 Conclusion

This project demonstrates how raw, unstructured data can be transformed into meaningful insights to improve the reliability and fairness of online examinations.
