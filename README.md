# AI Symptom Checker

## Overview

The **AI Symptom Checker** is a simple web application that predicts possible diseases based on user symptoms. This project demonstrates how **Artificial Intelligence can be used in healthcare** to assist users in early health awareness.
<img width="1400" height="849" alt="image" src="https://github.com/user-attachments/assets/2f2a91cc-bad9-4bcd-b4a9-778a1843a036" />



## Problem Statement

Many people cannot quickly understand their symptoms or decide whether they need medical attention. This project provides a **basic AI-based solution** to guide users with initial health insights.


## Solution

The system takes user inputs like fever, cough, and headache, and predicts a possible disease using a simple logic-based model. It acts as a **patient-centric healthcare assistant**.
<img width="3171" height="1828" alt="image" src="https://github.com/user-attachments/assets/0052cff3-5cb4-4c95-ac75-6ba23c45fb45" />



## Features

* Simple and user-friendly interface
* Symptom-based disease prediction
* Instant results
* Lightweight and fast
<img width="2048" height="1706" alt="image" src="https://github.com/user-attachments/assets/95f02535-ded7-4a42-819a-4efe5b768d40" />
<img width="510" height="351" alt="image" src="https://github.com/user-attachments/assets/7d9acc4a-3c15-4a16-af5b-c1e4550cecea" />




## Tech Stack

* Python
* Streamlit

##  Working

1. User selects symptoms
2. Input is processed
3. System predicts disease
4. Result is displayed instantly

## Code
```
import streamlit as st
Title
st.title("🏥 AI Symptom Checker")
st.write("Select your symptoms below:")
Input symptoms
fever = st.checkbox("Fever")
cough = st.checkbox("Cough")
headache = st.checkbox("Headache")
fatigue = st.checkbox("Fatigue")
cold = st.checkbox("Cold")
Simple prediction logic
def predict_disease(fever, cough, headache, fatigue, cold):
    if fever and cough and fatigue:
        return "Flu"
    elif headache and not fever:
        return "Migraine"
    elif cold and cough:
        return "Common Cold"
    elif fever and headache:
        return "Viral Infection"
    else:
        return "Mild Condition / No major disease"
Button
if st.button("Predict"):
    result = predict_disease(fever, cough, headache, fatigue, cold)
    
    st.success(f"🩺 Possible Disease: {result}")
    
    # Extra suggestion (important for interview)
    st.info("⚠️ This is only a basic prediction. Please consult a doctor for proper diagnosis.")
```

## How to Run

```bash
pip install streamlit
streamlit run app.py
```

## Output

The application provides a simple interface where users can select symptoms and get predictions instantly.


## Future Improvements

* Add Machine Learning model
* Increase number of symptoms
* Add chatbot support
* Improve prediction accuracy


## Learning Outcome

* Basics of AI in healthcare
* Building web apps using Streamlit
* End-to-end project development



