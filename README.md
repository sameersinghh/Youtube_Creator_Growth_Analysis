# YouTube Creator Analytics & Subscriber Prediction

## Overview

Developed a data analytics and machine learning pipeline to analyze the characteristics of the world's top YouTube channels using a dataset containing 995 creators across 28 performance, revenue, demographic, and engagement-related attributes.

The project investigates the relationship between subscriber growth, video views, uploads, monetization metrics, and country-level socio-economic indicators while implementing predictive models to estimate subscriber counts and perform title-level sentiment analysis.

---

## Dataset

**Source:** Global YouTube Statistics Dataset

### Dataset Size

* Records: 995 YouTube Channels
* Features: 28 Attributes

### Key Attributes

* Subscribers
* Video Views
* Upload Count
* Channel Category
* Country
* Monthly Earnings
* Yearly Earnings
* Video Views (Last 30 Days)
* Subscribers Gained (Last 30 Days)
* Channel Creation Year
* Population
* Urban Population
* Gross Tertiary Education Enrollment
* Unemployment Rate

---

## Project Workflow

### 1. Data Profiling & Quality Assessment

Performed exploratory inspection using:

* Data type validation
* Missing value analysis
* Descriptive statistics
* Duplicate detection

Key observations:

* 122 missing values in Country-related features
* 337 missing values in subscriber growth metrics
* No duplicate records detected

After preprocessing and null-value removal:

* Dataset reduced from **995 → 554 records**
* Retained only complete observations for downstream modeling

---

### 2. Feature Engineering

Removed non-contributing and highly sparse attributes:

```python
['Abbreviation',
 'created_month',
 'created_date',
 'Latitude',
 'Longitude']
```

Final dataset:

* 554 observations
* 23 cleaned features

---

## Exploratory Data Analysis

### Channel Creation Trend Analysis

Analyzed creator onboarding trends using:

```python
created_year
```

Visualized yearly channel creation frequency to identify platform growth patterns and creator adoption cycles.

---

### Category Distribution Analysis

Generated category-level distributions to identify dominant content niches.

Major categories analyzed:

* Music
* Entertainment
* Gaming
* Education
* Shows
* People & Blogs
* Sports

---

### Country-Level Creator Analysis

Aggregated channel counts by country to identify regions producing the highest concentration of top-performing creators.

---

### Socio-Economic Analysis

Investigated relationships between creator ecosystems and country-level indicators:

* Gross Tertiary Education Enrollment (%)
* Unemployment Rate
* Population
* Urban Population

Scatter plot analysis was performed to study education-employment relationships across creator-heavy countries.

---

## Correlation Analysis

Constructed a correlation matrix for:

```python
subscribers
video_views
uploads
lowest_monthly_earnings
highest_monthly_earnings
lowest_yearly_earnings
highest_yearly_earnings
video_views_for_the_last_30_days
subscribers_for_last_30_days
```

### Key Findings

| Relationship                 | Correlation |
| ---------------------------- | ----------- |
| Subscribers ↔ Video Views    | 0.85        |
| Video Views ↔ Earnings       | ~0.64       |
| Earnings ↔ Subscriber Growth | ~0.62       |
| Uploads ↔ Subscribers        | 0.07        |

Insights:

* Subscriber count is strongly driven by accumulated video views.
* Upload volume alone is a weak indicator of channel success.
* Monetization metrics exhibit near-perfect correlation with each other.
* Recent engagement metrics show moderate influence on subscriber acquisition.

Heatmaps were generated using Seaborn for multivariate interpretation.

---

## Machine Learning Models

### Linear Regression

Objective:

Predict subscriber count using:

```python
X = ['video views', 'uploads']
y = subscribers
```

Workflow:

* 80/20 train-test split
* Model training using Scikit-Learn Linear Regression
* Evaluation using MSE and R²

Results:

```text
R² Score = 0.867
```

The model explained approximately 86.7% of subscriber variance using only video views and upload count.

---

### Regularized Regression Models

Implemented:

* Ridge Regression
* Lasso Regression
* Elastic Net

Purpose:

* Control overfitting
* Evaluate coefficient regularization effects
* Compare robustness against standard linear regression

All models produced performance comparable to baseline regression, confirming strong linear dependence between views and subscribers.

---

### Tree-Based Modeling

Implemented:

#### Decision Tree Classifier

#### Random Forest Classifier

Used to evaluate feature importance and classification-based channel performance prediction.

Feature importance visualization highlighted:

* Video Views
* Upload Count

as the primary predictive signals.

---

## Natural Language Processing

### Channel Title Analysis

Performed text preprocessing on channel titles:

#### Text Cleaning

* Lowercasing
* Tokenization
* Punctuation Removal
* Stopword Removal

Libraries Used:

```python
NLTK
Counter
```

---

### Keyword Frequency Analysis

Most frequent title terms included:

* kids
* tv
* music
* official
* news
* rhymes
* songs

Used frequency distributions to identify naming patterns among high-performing channels.

---

### Sentiment Analysis

Implemented sentiment scoring using:

```python
TextBlob
```

Generated polarity scores for every channel title:

```python
-1 → Negative
 0 → Neutral
+1 → Positive
```

Stored sentiment scores as a new engineered feature:

```python
Title_Sentiments
```

for downstream analysis.

---

## Technologies Used

### Data Analysis

* Pandas
* NumPy

### Visualization

* Matplotlib
* Seaborn
* Plotly

### Machine Learning

* Scikit-Learn

### NLP

* NLTK
* TextBlob

### Development Environment

* Jupyter Notebook

---

## Key Outcomes

* Reduced raw dataset from 995 to 554 high-quality observations through preprocessing.
* Identified strong correlation (0.85) between video views and subscriber count.
* Built a subscriber prediction model achieving **R² = 0.867**.
* Demonstrated that upload frequency alone is not a strong growth driver.
* Quantified relationships between monetization metrics and audience growth.
* Extracted creator naming trends through NLP-based keyword analysis.
* Generated sentiment-based metadata from channel titles for future recommendation or clustering tasks.
