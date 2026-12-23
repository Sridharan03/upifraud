# 🛡️ UPI Fraud Detection System

<p align="center">
  <strong>Intelligent UPI Transaction Risk Analysis & Fraud Detection</strong>
</p>

<p align="center">
  A web-based project exploring suspicious UPI payment detection, transaction risk analysis and digital payment security.
</p>

<p align="center">
  <a href="https://upifraud-1.onrender.com/">Live Demo</a>
</p>

---
# Fraud Detection Dashboard Demo
https://upifraud-1.onrender.com


Overall workflow

1. What problem are you solving?
2. What is technically innovative about your solution?
3. How does your solution prevent or identify fraud better than a normal payment interface?
<img width="622" height="668" alt="Screenshot 2026-12-23 101022" src="https://github.com/user-attachments/assets/fd625725-2a81-44e9-acb6-78124e063dca" />

Understand the workflow with a real-life example

Imagine you want to send ₹10,000 to someone.

1. You enter the receiver's UPI ID.

2. You enter ₹10,000.

3. The system collects the transaction details.

4. The fraud detection model evaluates suspicious patterns.

5. The system predicts high risk.

6. A warning appears: "Potentially suspicious transaction. Please verify the receiver before proceeding."

This is the basic idea behind UPI fraud detection.

<img width="612" height="775" alt="image" src="https://github.com/user-attachments/assets/ef3d4249-3393-4a9d-a23a-a7feda8a2bf0" />


## 📌 Project Overview

The **UPI Fraud Detection System** is a web-based application designed to demonstrate how suspicious digital payment transactions can be identified and evaluated.

With the increasing use of Unified Payments Interface (UPI) for digital transactions, identifying potentially fraudulent activities is an important part of financial security.

This project explores a payment interface combined with a fraud-awareness and transaction-risk analysis workflow.

The system aims to help users understand suspicious payment scenarios and how machine learning can support fraud detection.

## 🎯 Project Objectives

- Understand common UPI fraud scenarios.
- Identify potentially suspicious transactions.
- Explore machine learning-based fraud classification.
- Analyze transaction details and risk indicators.
- Improve awareness of digital payment security.
- Demonstrate a user-friendly payment security interface.

## ✨ Application Features

- **Payment Interface:** Recipient identification and transaction amount entry.
- **Recent Contacts:** Displays frequently used or recognized contacts.
- **Suspicious Contact Indicators:** Demonstrates flagged and unknown recipient scenarios.
- **Transaction Authorization Demo:** Simulated payment authorization workflow.
- **Security Verification Demo:** Demonstrates a security verification stage.
- **Risk Awareness:** Highlights potentially high-risk transaction scenarios.

*Note: These are features visible in the deployed interface. Actual fraud-classification and backend capabilities should be documented only after verification.*

## 🔄 System Workflow

```mermaid
flowchart TD
    A([Start Application]) --> B[Open Payment Portal]
    B --> C[Enter Recipient Details]
    C --> D[Enter Transaction Amount]
    D --> E[Review Recipient Information]
    E --> F{Risk Analysis}
    F -->|Low Risk| G[Display Normal Risk Result]
    F -->|High Risk| H[Display Security Warning]
    G --> I[Simulated Authorization]
    H --> J[Review Warning]
    I --> K[Display Demo Result]
    J --> K
    K --> L([End])
```

The diagram describes the intended fraud-analysis workflow. The actual risk-analysis implementation must be confirmed in the source code.

## 🧠 How the System Works

### 1. User Input
The user enters the recipient identifier and transaction amount.

### 2. Recipient Evaluation
The application can evaluate recipient-related information, including whether the contact is known, unknown or flagged.

### 3. Transaction Risk Analysis
A fraud detection model, if implemented, can evaluate transaction attributes and identify suspicious patterns.

### 4. Risk Classification
Transactions can be categorized into:
- Low Risk
- Medium Risk
- High Risk

### 5. Security Alert
Potentially suspicious transactions should trigger a warning and allow the user to stop and review the payment.

### 6. Result
The application displays the appropriate transaction-risk or demonstration result.

## 🛠️ Technology Stack

The exact implementation stack must be confirmed from the project source code.

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | To be verified | User interface |
| Styling | To be verified | Responsive design |
| Backend | To be verified | Application logic and APIs |
| Programming Language | To be verified | Application development |
| Machine Learning | To be verified | Fraud classification, if implemented |
| Database | To be verified | Transaction data storage, if implemented |
| Deployment | Render | Application hosting |
| Version Control | Git & GitHub | Source code management |

### Technologies to document if actually used

- React – Component-based frontend development.
- TypeScript / JavaScript – Application programming.
- Tailwind CSS – Responsive UI styling.
- Python – Machine learning development.
- Scikit-learn – Fraud classification models.
- Pandas & NumPy – Data processing.
- Flask / FastAPI / Node.js – Backend API development.
- PostgreSQL / MongoDB – Database management.

These are possible technologies, not a claim that all of them are used in this project.

## 🏗️ Application Architecture

```mermaid
flowchart TD
    A[User] --> B[Web Interface]
    B --> C[Backend API]
    C --> D[Input Validation]
    D --> E[Transaction Analysis]
    E --> F[ML Model - If Implemented]
    F --> G[Risk Classification]
    G --> H[Result / Security Alert]
    C <--> I[(Database - If Implemented)]
```

## 🌐 Live Deployment

**Live Application:** https://upifraud-1.onrender.com/

The application is deployed using Render.

## 🚀 Getting Started

### Prerequisites

Install the tools required by the actual project:

- Git
- Node.js or Python, depending on the implementation
- Code editor such as Visual Studio Code

### Installation

```bash
# Clone the repository
git clone YOUR_GITHUB_REPOSITORY_URL

# Navigate into the project
cd YOUR_PROJECT_FOLDER
```

Install dependencies using the appropriate package manager.

For Node.js projects:

```bash
npm install
npm run dev
```

For Python projects:

```bash
pip install -r requirements.txt
```

Refer to the project's actual configuration files for the correct startup command.

## 🔐 Security Considerations

- Never request or store real UPI PINs.
- Never collect real banking OTPs.
- Do not store passwords or financial credentials in plain text.
- Validate and sanitize transaction inputs.
- Use secure authentication and HTTPS.
- Keep sensitive configuration in environment variables.
- Use simulated payment credentials for demonstrations.

## 🎓 Learning Outcomes

This project provides an opportunity to understand:

- Frontend web development.
- Digital payment workflows.
- UPI fraud awareness.
- Transaction risk analysis.
- Machine learning applications in financial security.
- Web application deployment.
- Software architecture and security principles.

## 🔮 Future Enhancements

- Integrate a trained machine learning fraud detection model.
- Develop a transaction risk scoring engine.
- Add explainable AI (XAI) for fraud predictions.
- Create a transaction monitoring dashboard.
- Introduce historical fraud pattern analysis.
- Add secure authentication and role-based access.
- Evaluate the model using precision, recall, F1-score and ROC-AUC.
- Integrate a properly authorized payment gateway sandbox.

## 👨‍💻 Developer

**Sridharan P.**

B.Tech – Electronics and Communication Engineering

Interests: Artificial Intelligence | Machine Learning | Python | Full-Stack Development

GitHub: https://github.com/Sridharan03

---

<p align="center">
  <strong>Building technology for safer digital payments.</strong>
</p>
