🚀 Network Intrusion Detection System (Machine Learning)
📌 Overview

This project implements a basic Network Intrusion Detection System (IDS) using a Random Forest Classifier.
It analyzes network traffic features and classifies them as normal or potential attack traffic.

Additionally, it includes:

📊 Model evaluation metrics
🤖 Explainable AI using feature importance
⚡ Real-time user input prediction
🚨 Attack severity classification
🧠 Features
Machine Learning-based traffic classification
Random Forest model for prediction
Feature importance visualization (Explainable AI)
Real-time prediction via user input
Attack severity levels:
🟢 Normal Traffic
🟡 Low Risk Attack
🟠 Medium Risk Attack
🔴 High Risk Attack
🛠️ Tech Stack
Python
Pandas
NumPy
Scikit-learn
Matplotlib
📂 Dataset

A sample dataset is used with the following features:

flow_duration → Duration of network flow
packet_count → Number of packets
byte_count → Total bytes transferred
label →
0 = Normal Traffic
1 = Attack

⚠️ Note: This is a small synthetic dataset for demonstration purposes only.

⚙️ How It Works
1. Data Preparation
Load dataset
Split into training and testing sets
2. Model Training
Train a Random Forest Classifier
3. Evaluation
Accuracy Score
Classification Report
4. Explainable AI
Feature importance analysis
5. Prediction
User inputs new traffic data
Model predicts:
Normal or Attack
If attack → severity level
▶️ How to Run
Step 1: Install Dependencies
pip install pandas numpy matplotlib scikit-learn
Step 2: Run the Script
python ids_model.py
Step 3: Enter Input

Example:

Flow Duration: 300
Packet Count: 90
Byte Count: 15000
📊 Sample Output
Accuracy score
Classification report
Feature importance graph
Prediction result with severity level
⚠️ Limitations
Very small dataset (not suitable for real-world use)
Rule-based severity classification
No real-time packet capture
🚀 Future Improvements
Use real datasets (CICIDS2017, NSL-KDD)
Add more network features
Implement real-time traffic capture
Build a web dashboard (Streamlit/Flask)
Use advanced models (XGBoost, Deep Learning)
Add SHAP for better explainability
📌 Use Cases
Educational purposes
Machine Learning practice
Cybersecurity mini-project
🤝 Contributing

Contributions are welcome! Feel free to fork this repo and improve it.

📜 License

This project is open-source and available under the MIT License.

👨‍💻 Author

krishnaja javvaji 
output:
<img width="1920" height="1080" alt="Screenshot 2026-03-29 173137" src="https://github.com/user-attachments/assets/22251e14-097b-4500-9012-1d649b8612e5" />
