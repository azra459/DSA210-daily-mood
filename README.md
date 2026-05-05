# DSA210-daily-mood
Daily Mood Analysis and Prediction

This project is developed for the DSA 210 (Introduction to Data Science) course. It analyzes how daily habits and academic factors affect mood and applies machine learning models to predict mood (happy / neutral / sad).

Dataset

The dataset consists of daily observations collected over 40 days (March – April 2026).

Each row represents one day and includes behavioral, academic, and environmental factors.

Features
date: Observation date  
mood: Target variable (happy / neutral / sad)  
sleep: Sleep duration (hours)  
social_media_time: Time spent on social media (hours)  
exercise: Whether exercise was done (1 = yes, 0 = no)  
study_hours: Study duration (hours)  
exam_day: Whether there was an exam (1/0)  
assignment_due: Whether there was a deadline (1/0)  
days_to_exam: Days remaining to the nearest exam  
days_to_assignment: Days remaining to the nearest assignment  
weather: Weather condition (sunny / cloudy / rainy)  
Project Structure  
.
├── mood_data.csv  
├── eda_and_hypothesis_tests.ipynb  
├── ml_modeling.ipynb  
├── hypothesis_test_results.csv  
├── model_results.csv  
├── figures/  
├── README.md  

Hypotheses Tested  
H1: Less sleep leads to worse mood  
H2: More social media usage leads to worse mood  
H3: Exercise improves mood  
H4: Approaching exams negatively affects mood  
H5: Approaching deadlines negatively affects mood  
H6: Study hours are related to mood  

Results are stored in:

hypothesis_test_results.csv
figures/

Machine Learning Modeling

Three classification models were trained to predict mood.

Models  
Decision Tree  
k-Nearest Neighbors (k=5)  
Random Forest  
Evaluation  
Train/Test split: 80/20  
Cross-validation  
Accuracy  
Confusion matrix  
Classification report  

Results are stored in:  

model_results.csv  
figures/  
