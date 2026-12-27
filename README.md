# Student Mental Health & Wellbeing Analysis | Power BI |Excel

## Project Overview

Student mental wellbeing is often discussed in relation to academic performance. Students who struggle academically are commonly assumed to be more likely to experience mental health challenges.

However, does good academic performance necessarily indicate good mental wellbeing?

This project explores that question by analysing the lifestyle and environmental characteristics of high-performing students with different mental wellbeing levels.

Using Power BI and DAX, I developed a comparative analysis to identify patterns and differences between these groups and understand which factors are most strongly associated with their mental wellbeing.

## Problem Statement

**What distinguishes high-performing students with good mental health from high-performing students with poor mental health?**

The analysis focuses on students with an academic performance score of 75 or above and compares their lifestyle, social, and environmental characteristics.

## Project Objectives

- Identify high-performing students with different mental wellbeing levels.
- Compare lifestyle habits such as sleep, physical activity, and screen time.
- Examine the role of social support and external pressures.
- Identify the characteristics with the largest differences between the two groups.
- Translate the findings into practical recommendations for educational institutions.

## Dataset Description

The project uses a synthetic student mental health and wellbeing dataset containing:

| Dataset Details | Information |
|---|---|
| Total Records | 1,000,000 |
| Total Features | 20 |
| Age Range | 17–29 |
| Data Type | Synthetic |

### Key Features

The dataset includes:

- **Academic Factors:** Academic performance, academic year, study hours, exam pressure.
- **Mental Health Indicators:** Stress level, anxiety score, depression score, mental health index, risk level, dropout risk, burnout score.
- **Lifestyle Factors:** Sleep hours, physical activity, screen time, internet usage.
- **Social & Environmental Factors:** Social support, financial stress, family expectations.

## My Analytical Approach

### 1. Understanding the Problem

Rather than comparing students with high and low academic performance, I wanted to investigate students who were already performing well academically.

The idea was to understand whether two students with similar academic achievement could have noticeably different mental wellbeing levels.

### 2. Data Preparation

I imported the dataset into Power BI and explored its structure, columns, and data types.

The relevant academic, lifestyle, social, and environmental fields were prepared for analysis. I then created a classification to isolate the high-performing student population.

### 3. Student Segmentation

I used two analytical thresholds:

- Academic Performance ≥ 75 to identify high-performing students.
- Mental Health Index ≥ 7 to classify healthy high performers.

The resulting groups were:

| Group | Classification |
|---|---|
| Healthy High Performers | Academic Performance ≥ 75 and Mental Health Index ≥ 7 |
| At-Risk High Performers | Academic Performance ≥ 75 and Mental Health Index < 7 |
| Other | Students who do not meet the high-performance threshold |

*Note: These thresholds are analytical choices for this project, not clinical definitions or medical diagnostic criteria.*

### 4. Factors Selected for Comparison

I compared the two groups across three broad categories:

**Lifestyle Factors**
- Sleep Hours
- Physical Activity
- Screen Time

**Social Factors**
- Social Support

**External Pressures**
- Financial Stress
- Family Expectations
- Exam Pressure

The objective was to identify which characteristics showed the most noticeable differences between the groups.

## Technical Implementation – Power BI & DAX

I used DAX to create calculated columns and measures for the comparative analysis.

### 1. Student Classification

Created a calculated column to classify high-performing students based on academic performance and mental health index.

```DAX
High Performers =
IF(
    'student_mental_health_burnout_1'[academic_performance] >= 75,
    IF(
        'student_mental_health_burnout_1'[mental_health_index] >= 7,
        "Healthy High Performer",
        "At-Risk High Performer"
    ),
    "Other"
)
```

### 2. Characteristics Table

Created a disconnected table using `DATATABLE()` to dynamically compare different characteristics.

```DAX
Characteristics =
DATATABLE(
    "Characteristic", STRING,
    {
        {"Sleep Hours"},
        {"Physical Activity"},
        {"Social Support"},
        {"Screen Time"},
        {"Financial Stress"},
        {"Family Expectation"},
        {"Exam Pressure"}
    }
)
```

### 3. Dynamic Average Measure

Used `SWITCH()` and `SELECTEDVALUE()` to return the average value of the selected characteristic.

```DAX
Characteristic Average =
SWITCH(
    SELECTEDVALUE(Characteristics[Characteristic]),

    "Sleep Hours", [Average Sleep Hours],
    "Physical Activity", [Average Physical Activity],
    "Social Support", [Average Social Support],
    "Screen Time", [Average Screen Time],
    "Financial Stress", [Average Financial Stress],
    "Family Expectation", [Average Family Expectation],
    "Exam Pressure", [Average Exam Pressure],

    BLANK()
)
```

### 4. Group-wise Comparison

Used `CALCULATE()` to evaluate the average characteristics separately for Healthy High Performers and At-Risk High Performers.

```DAX
Healthy High Performer Average =
CALCULATE(
    [Characteristic Average],
    'student_mental_health_burnout_1'[High Performers]
        = "Healthy High Performer"
)
```

```DAX
At-Risk High Performer Average =
CALCULATE(
    [Characteristic Average],
    'student_mental_health_burnout_1'[High Performers]
        = "At-Risk High Performer"
)
```

### 5. Percentage Difference

Created a measure to compare the percentage difference between the two groups.

```DAX
Difference % =
DIVIDE(
    [Healthy High Performer Average] -
    [At-Risk High Performer Average],
    [At-Risk High Performer Average],
    0
)
```

A positive value indicates a higher average in the healthy group, while a negative value indicates a higher average in the at-risk group.

## Visualizations Developed

### Chart 1: Lifestyle & Environmental Profile of High Performers

A clustered bar chart comparing the average characteristics of Healthy High Performers and At-Risk High Performers.

**Purpose:** To understand how the two groups differ across lifestyle habits, social support, and external pressures.

### Chart 2: Characteristics Differentiating High Performers by Mental Wellbeing

A bar chart displaying the percentage difference between the two groups.

**Purpose:** To identify which characteristics have the largest observed gaps and deserve further attention.

## Key Findings & Insights

The comparison revealed several interesting patterns:

| Characteristic | Observed Difference |
|---|---:|
| Physical Activity | +46.43% in healthy group |
| Sleep Hours | +16.98% in healthy group |
| Family Expectations | 22.83% higher in at-risk group |
| Financial Stress | 20.86% higher in at-risk group |

### 1. Physical Activity

Healthy High Performers reported approximately 46.43% more physical activity than At-Risk High Performers.

This was the largest observed difference in the comparison.

### 2. Sleep

The healthy group reported approximately 16.98% more sleep, suggesting an association between sleep habits and better mental wellbeing.

### 3. Family Expectations

At-Risk High Performers reported approximately 22.83% higher family expectation levels, highlighting the potential importance of external academic and family pressures.

### 4. Financial Stress

The at-risk group reported approximately 20.86% higher financial stress, indicating that financial pressure may be an important factor to consider when examining student wellbeing.

*These findings represent associations and observed differences in the dataset. They do not establish causation.*

## Recommendations

Based on the observed patterns, educational institutions could consider:

- Encouraging sports, fitness activities, and regular physical movement.
- Promoting healthier sleep routines, especially during examinations.
- Conducting parent-awareness sessions to encourage balanced academic expectations.
- Improving awareness of scholarships and financial assistance.
- Providing accessible and confidential counselling services.
- Extending wellbeing initiatives to high-performing students rather than focusing only on students with academic difficulties.

## Conclusion

The analysis highlights that academic success does not necessarily indicate good mental wellbeing.

Even students who perform well academically may experience challenges associated with lifestyle habits and external pressures.

My biggest takeaway from this project was that data analytics is not just about calculating averages or creating visualizations. It involves asking the right questions, exploring patterns, comparing relevant factors, and translating observations into meaningful recommendations.

## Skills Demonstrated

- Data Preparation and Exploration
- Exploratory Data Analysis (EDA)
- Microsoft Power BI
- DAX Measures and Calculated Columns
- Data Segmentation
- Dynamic Measures
- Comparative Analysis
- Data Visualization
- Analytical Thinking

## Future Scope

- Explore relationships between additional lifestyle and mental health indicators.
- Investigate differences across academic years and age groups.
- Develop an interactive dashboard with additional filters and drill-down analysis.
- Explore predictive modelling to investigate student wellbeing risk patterns, with appropriate validation.

---

**Disclaimer:** This project uses synthetic data for educational and analytical purposes. The findings should not be interpreted as medical conclusions or used for individual mental health diagnosis.
