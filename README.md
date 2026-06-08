Objective

The objective of this project was to analyze factors associated with gaming addiction and identify patterns related to gaming behavior, academic performance, psychological factors, and addiction severity.

Dataset Overview

The dataset contains information about gamers, including:

Age
Daily playtime hours
Weekly play sessions
Late-night gaming hours
Sleep hours
Stress score
Loneliness score
Impulsiveness score
GPA/Performance score
Addiction score
Data Preprocessing
Missing values in the gpa_or_performance_score column were filled with 0.
Duplicate records were checked and analyzed.
Descriptive statistics and data structure were explored using info() and describe().
Exploratory Data Analysis (EDA)
1. Age vs Gaming Time

A bar chart was used to analyze gaming hours across different ages.

Insight:

Players aged 23 years showed the highest daily gaming time in the dataset.
2. Gaming Hours vs Academic Performance

Players were grouped into:

Low (0–2 hours)
Medium (2–4 hours)
High (4+ hours)

Average GPA/performance was compared across these groups.

Insight:

Academic/work performance varies with gaming duration, helping identify whether excessive gaming impacts productivity.
3. Addiction Severity Distribution

A count plot was used to visualize addiction severity levels.

Insight:

The distribution highlights how many users fall into different addiction categories and helps identify high-risk groups.
4. Behavioral Pattern Analysis

Histograms were created for:

Daily playtime hours
Late-night gaming hours
Weekend playtime hours
Maximum consecutive gaming hours

Insight:

These visualizations reveal common gaming habits and the presence of extreme gaming behaviors.
5. Relationship Between Variables

Pair plots were generated for:

Daily playtime hours
Weekly play sessions
Stress score
Addiction score

Insight:

Increased gaming frequency and stress levels appear to be associated with higher addiction scores.
Machine Learning Component

A Random Forest Regressor was trained to predict addiction scores using:

Daily playtime hours
Late-night gaming hours
Weekly play sessions
Consecutive gaming hours
Stress score
Loneliness score
Impulsiveness score
Sleep hours
Key Findings
Age influences gaming behavior.
Excessive gaming may impact academic/work performance.
Psychological factors such as stress, loneliness, and impulsiveness contribute to addiction levels.
Gaming frequency and late-night sessions are strong indicators of addiction risk.
Conclusion

The analysis demonstrates that gaming addiction is influenced by both behavioral and psychological factors. By understanding these relationships, educators, parents, and mental health professionals can better identify at-risk individuals and promote healthier gaming habits.
