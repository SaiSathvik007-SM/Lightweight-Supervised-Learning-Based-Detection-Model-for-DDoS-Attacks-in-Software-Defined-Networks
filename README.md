# Lightweight-Supervised-Learning-Based-Detection-Model-for-DDoS-Attacks-in-Software-Defined-Networks
# DDoS Attack Detection in Software-Defined Networks

This project presents a **lightweight supervised machine learning–based detection model** for identifying Distributed Denial-of-Service (DDoS) attacks in **Software-Defined Networks (SDN)**. The proposed approach focuses on achieving high detection accuracy while maintaining low computational overhead, making it suitable for real-time SDN environments.

The system evaluates multiple supervised learning models, including **Artificial Neural Networks (ANN), Random Forest (RF), Support Vector Machine (SVM), and K-Nearest Neighbors (KNN)**, using network traffic data. Feature selection and preprocessing techniques are applied to improve performance and reduce latency. The model is validated on the **CICDDoS2019 dataset**, demonstrating effective detection of malicious traffic flows.

---

## Features

- **Lightweight DDoS Detection**
  Designed to operate efficiently in SDN controllers with minimal latency.

- **Supervised Machine Learning Models**
  Implements and compares ANN, Random Forest, SVM, and KNN classifiers.

- **Feature Selection & Preprocessing**
  Reduces dimensionality and improves detection accuracy.

- **High Detection Accuracy**
  Achieves strong performance in terms of accuracy, precision, recall, and F1-score.

- **SDN-Oriented Design**
  Suitable for integration into real-time SDN environments.

---

## Technology Stack

- **Programming Language:** Python  
- **Machine Learning Models:** ANN, Random Forest, SVM, KNN  
- **Frameworks & Libraries:** Scikit-learn, TensorFlow / Keras  
- **Dataset:** CICDDoS2019  
- **Domain:** Cyber Security, Software-Defined Networking (SDN)

---

## Project Objective

The primary objective of this project is to design and evaluate a **computationally efficient DDoS detection framework** for SDN environments. By leveraging supervised learning techniques and optimized feature selection, the system aims to enhance network security while preserving real-time performance.

---

## Methodology Overview

- Network traffic data collection from the CICDDoS2019 dataset  
- Data preprocessing and normalization  
- Feature selection to reduce redundancy  
- Model training using supervised learning algorithms  
- Performance evaluation using accuracy, precision, recall, F1-score, and inference time  

---

## Results Summary

- **ANN** achieved the highest detection accuracy  
- **Random Forest** provided a strong balance between accuracy and computational efficiency  
- **SVM and KNN** demonstrated reliable performance with lower complexity  
- The proposed model effectively detects DDoS attacks with minimal impact on SDN controller performance

---

## Use Cases

- Intrusion detection systems in SDN  
- Real-time network traffic monitoring  
- Cyber security analytics  
- Research and experimentation in SDN security

---

## Note

This project emphasizes **detection efficiency, scalability, and real-time applicability** rather than UI design. It is intended for research and deployment in SDN-based network security environments.

---

## Author

Sai Sathvik  
