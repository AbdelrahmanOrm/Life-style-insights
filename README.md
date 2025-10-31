# Life Style Data Analysis

A comprehensive data analysis project exploring patterns and relationships in lifestyle data using Python.  
This notebook demonstrates the full workflow of **data preprocessing, visualization, and insights extraction** — perfect for anyone interested in data analytics or machine learning foundations.



##  Project Overview

The **Life Style Analysis** project aims to uncover how various lifestyle factors (like diet type, workout habits, and body-related features) interact and influence one another.  
Using Python’s data science libraries, the notebook walks through:

- Cleaning and preprocessing the dataset  
- Encoding categorical data for analysis  
- Visualizing distributions and correlations  
- Drawing insights and conclusions from real-world data  


##  Key Objectives

- Handle categorical data through encoding techniques  
- Perform **exploratory data analysis (EDA)** on multiple lifestyle factors  
- Use **visualization tools** to detect trends and relationships  
- Build a foundation for potential **machine learning models** (e.g., classification or clustering)



##  Technologies Used

| Tool / Library | Purpose |
|-----------------|----------|
| **Python** | Main programming language |
| **pandas** | Data cleaning and manipulation |
| **NumPy** | Numerical operations |
| **Matplotlib** | Basic visualization |
| **Seaborn** | Statistical data visualization |
| **Jupyter Notebook** | Interactive analysis environment |



##  Dataset

The dataset used includes categorical and numerical attributes describing user lifestyle patterns.  
Example features:

| Feature | Description |
|----------|-------------|
| `Gender` | Male / Female |
| `Workout_Type` | Type of physical activity performed |
| `meal_type` | Type of meal consumed |
| `diet_type` | Vegetarian / Non-vegetarian / Other |
| `cooking_method` | Common method used for preparing food |
| `Name of Exercise` | Exercise performed during workouts |
| `Benefit` | Health benefit or goal of the exercise |
| `Target Muscle Group` | Muscles affected by the exercise |
| `Body Part` | Body region targeted |
| `Type of Muscle` | Muscle classification |
| `Burns_Calories_Bin` | Calorie burn category (binned) |




##  Exploratory Data Analysis (EDA)

Key steps in the notebook include:

- Checking data types and missing values  
- Encoding categorical features for numerical analysis  
- Exploring feature relationships using:
  - **Heatmaps**
  - **Bar plots**
  - **Box plots**
  - **Pair plots**

Example visualization snippet:

```python
sns.countplot(data=df, x='diet_type', hue='Gender')
plt.title('Distribution of Diet Types by Gender')
plt.show()
```

##  Insights & Observations

- Balanced representation between genders in the dataset

- Clear trends between workout type and calories burned

- Certain diet types show correlation with specific target muscle groups

- Visualization highlights distinct lifestyle clusters that can be further analyzed using ML models
