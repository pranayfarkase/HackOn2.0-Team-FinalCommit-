AI Emergency Triage Assistant
Project Overview

The AI Emergency Triage Assistant is a smart hospital support system designed to help doctors quickly prioritize patients in emergency situations. When a patient arrives at the hospital, the doctor performs a quick diagnosis and enters basic patient information such as symptoms and vital signs into the system.

The system uses machine learning to calculate an Emergency Score that represents the severity of the patient's condition. Based on this score, the platform prioritizes patients and helps medical staff decide which patient requires immediate treatment.

In addition to severity prediction, the system also assists hospitals in managing emergency ward capacity during peak times, ensuring that critical patients always receive priority treatment.

Problem Statement

Hospitals often experience overcrowded emergency departments, especially during peak hours. Doctors must quickly determine which patient requires immediate attention. Manual triage can sometimes lead to delays or misprioritization.

This project aims to solve this issue by introducing an AI-assisted triage system that provides faster and more data-driven decision support for medical staff.

Key Features
AI-Based Emergency Scoring

The system analyzes patient information such as:

Age

Symptoms

Heart Rate

Blood Pressure

Oxygen Saturation

Body Temperature

Using a machine learning model, the system generates an Emergency Score that classifies the patient's urgency level.

Smart Patient Priority Queue

After calculating the emergency score, the system automatically places the patient in a priority queue so doctors can instantly see which patients need urgent treatment.

Example classification:

Critical – Immediate medical attention required

High Risk – Urgent treatment required

Moderate – Can wait for a short time

Low Priority – Non-emergency case

Emergency Ward Load Management

During peak hospital hours, emergency wards can become full. The system continuously monitors ward capacity and patient severity levels.

If a new critical patient arrives while the emergency ward is full, the system analyzes existing patient scores and recommends which lower-risk patient can be safely transferred to the general ward. This ensures that critical patients always receive emergency care.

Doctor Decision Support Dashboard

The platform provides a real-time dashboard where doctors can view:

Patient list

Emergency scores

Treatment priority

Ward allocation status

This helps doctors quickly understand the emergency department status.

Future Scope
Pre-Arrival Emergency Prediction

In the future, the system can be integrated with ambulance services.

Paramedics or doctors in the ambulance can enter patient data before reaching the hospital. The AI model will calculate the emergency score and send the information to the hospital in advance.

This allows hospitals to:

Prepare ICU beds in advance

Alert emergency staff

Reduce treatment delay

System Workflow

Patient arrives at hospital emergency department.

Doctor performs a quick initial diagnosis.

Patient vitals and symptoms are entered into the system.

The machine learning model calculates an Emergency Score.

The patient is placed in the priority treatment queue.

The system checks emergency ward capacity.

If the ward is full, the system recommends shifting lower-risk patients to the general ward.

Doctors receive alerts for critical cases.

Technology Stack
Frontend

React.js

Backend

Python Flask

Database

MongoDB

Machine Learning

Python
Scikit-learn

Development Tools

The following tools were used during development:

Visual Studio Code – Main development environment

Kaggle – Medical datasets for model training

CodeShare – Real-time code collaboration between team members

Google Gemini – Assistance for medical domain understanding and research

Project Architecture

Frontend (React.js)
⬇
Flask Backend API
⬇
Machine Learning Model (Scikit-learn)
⬇
MongoDB Database
⬇
Doctor Dashboard & Emergency Queue

Expected Impact

The AI Emergency Triage Assistant can significantly improve emergency department efficiency by:

Reducing patient waiting time

Assisting doctors in prioritizing critical patients

Optimizing hospital emergency ward utilization

Improving overall patient care during peak hospital hours
