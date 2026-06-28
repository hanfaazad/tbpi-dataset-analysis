# Traumatic Brachial Plexus Injury (TBPI) — Clinical Data Analysis

## Overview
Analysis of a real-world clinical database of 170 patients diagnosed with 
Traumatic Brachial Plexus Injury (TBPI) from Brazil, covering multi-domain 
recovery scoring across three research questions.

## Dataset
- **Source:** Public TBPI Database (Brazilian research group)
- **Patients:** 170
- **Files:** Admission, Follow-up, Surgical, Participants
- **Total columns:** 916+

## Research Questions
1. Which injury type had better recovery?
2. Does early surgery lead to better outcomes?
3. Which age group showed better recovery?

## Methodology
- Recovery scored across 10+ domains: muscle strength, range of motion, 
  Tinel sign, sensation, pain, trophism, scar, and kinesiology
- Recovery Score = Follow-up value − Baseline (admission) value
- Statistical testing: Kruskal-Wallis (non-parametric)
- Visualizations: violin plots per domain per research question

## Key Finding
Early surgery (within 6 months) was significantly associated with better 
nerve regeneration — Tinel sign recovery (p=0.024) was the only 
statistically significant result across all analyses.

## Tools & Libraries
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy

## Author
Hanfa Azad — Physics graduate transitioning into Data Science  
