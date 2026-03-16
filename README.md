# Digital Behavior Based Mental Fatigue Detection using Machine Learning

## Project Overview

Mental fatigue caused by excessive smartphone usage is becoming increasingly common.
This project analyzes digital behavior patterns such as screen time, notifications, sleep hours, and device usage to predict the **mental fatigue level** of users.

The model classifies fatigue into three categories:

* Low Fatigue
* Medium Fatigue
* High Fatigue

Using machine learning techniques, this system helps identify early signs of digital burnout.

---

## Dataset Features

The dataset includes behavioral smartphone metrics:

| Feature         | Description               |
| --------------- | ------------------------- |
| ScreenTime      | Daily screen usage hours  |
| Unlocks         | Number of phone unlocks   |
| NightUsage      | Night-time phone activity |
| BatteryDrain    | Battery consumption       |
| Notifications   | Notifications received    |
| SleepHours      | Daily sleep duration      |
| TypingErrorRate | Typing mistakes indicator |
| ActivityLevel   | Physical activity level   |

---

## Machine Learning Approach

Steps performed in the project:

1. Data preprocessing
2. Feature engineering
3. Label generation (Fatigue Score Logic)
4. Label encoding
5. Train-test split
6. Model training using **XGBoost**
7. Performance evaluation

---

## Model Configuration

```
XGBClassifier(
    n_estimators = 300
    learning_rate = 0.05
    max_depth = 6
    subsample = 0.8
    colsample_bytree = 0.8
)
```

---

## Model Performance

Evaluation metrics used:

* Accuracy Score
* Classification Report
* Confusion Matrix
* ROC AUC Curve

The ROC curve visualization helps understand how well the model distinguishes between fatigue levels.

---

## ROC Curve Visualization

![ROC Curve](images/roc_multiclass.png)

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* Matplotlib
* Google Colab

---

## Key Insights

* High screen time and notification frequency strongly correlate with fatigue.
* Reduced sleep hours significantly increases fatigue probability.
* Passive app usage patterns show a measurable effect on mental fatigue levels.

---

## Future Improvements

Possible extensions of this project:

* Real-time fatigue prediction
* Mobile usage monitoring application
* Integration with wearable health data
* Deep learning model experimentation

---

## Author

**Komal Nayan Sawant**
MSc Data Science
Mumbai, India
