# Unsupervised Anomaly Detection in BMS / SCADA Systems

## Overview
Building Management Systems (BMS) and SCADA platforms continuously collect
sensor and operational data from equipment such as chillers, pumps,
and air handling units. In many real-world scenarios, abnormal or faulty
behavior is not labeled in advance.

This project demonstrates how **unsupervised machine learning** can be used
to detect abnormal behavior by learning what *normal operation* looks like,
without relying on predefined failure labels.

The emphasis is on **early warning, interpretability, and human-in-the-loop
decision support**, rather than automated fault diagnosis.

---

## Problem Statement
In operational infrastructure environments:
- Failures are rare
- Labels are incomplete or unavailable
- New failure modes may emerge over time

This project addresses the question:
> *Does this system behavior deviate significantly from normal operation?*

The objective is to flag unusual observations that warrant human investigation,
not to automatically classify failures.

---

## Data Strategy
Due to the sensitive and proprietary nature of real SCADA data,
a **synthetic dataset** is generated to simulate realistic operational behavior.

The dataset represents mostly normal system operation with a small fraction
of rare, abnormal conditions injected to mimic real-world anomalies.

Features include:
- Average temperature
- Power consumption
- Runtime hours per day
- Load percentage
- Alarm count

No anomaly or failure labels are provided to the model.

---

## Exploratory Data Analysis (Unsupervised)
EDA focuses on understanding **normal system behavior**, including:
- Typical value ranges and variability
- Natural correlations between operational signals
- Distribution and density of observations

Rather than comparing normal vs faulty states, the analysis establishes
a baseline definition of *normality*.

---

## Modeling Approach
An **Isolation Forest** model is used for anomaly detection.

This model is well-suited because:
- It does not require labeled data
- It assumes anomalies are rare and isolated
- It aligns with the intuition that abnormal behavior lies far
  from dense regions of normal operation

All features are scaled prior to modeling to ensure balanced contribution.

---

## Evaluation & Interpretation
In unsupervised learning, evaluation focuses on **reasonableness and usefulness**
rather than accuracy metrics.

The model is assessed by:
- Verifying that only a small fraction of data is flagged as anomalous
- Confirming that detected anomalies exhibit extreme operational values
- Visual inspection of anomalies relative to normal behavior clusters

Detected anomalies represent **signals for investigation**, not confirmed faults.

---

## Limitations & Ethical Considerations
- The model assumes historical data represents normal behavior.
- Legitimate operational changes (e.g., seasonal load shifts)
  may be flagged as anomalies.
- Anomalies do not necessarily imply faults or safety risks.

Model outputs should support human investigation and must not
trigger automated actions without expert review.

---

## Conclusion
This project illustrates how unsupervised machine learning can provide
early warning capabilities in BMS / SCADA environments without requiring
failure labels.

By focusing on learning normal behavior and supporting human interpretation,
the approach offers a scalable and responsible method for monitoring
complex infrastructure systems.

---

## Tools & Technologies
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

## Author
Sandesh Duduskar
