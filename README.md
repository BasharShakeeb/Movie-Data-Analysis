# Movie Data Analysis Project

## 📌 Overview
This project involves a comprehensive analysis of a movie dataset (containing information similar to TMDB or Netflix datasets). The goal is to explore trends, understand user preferences, and identify factors that contribute to a movie's popularity and ratings.

The analysis is performed using Python in a Jupyter Notebook (`anaysis.ipynb`), where raw data is cleaned, processed, and visualized to generate actionable insights.

## 🛠 Functions & Analysis Steps
The project implements several key functionalities to process the data:

### 1. Data Loading & Inspection
- **Loading**: Reads the raw data from `mymoviedb.csv`.
- **Inspection**: Checks various attributes like Release Date, Popularity, Vote Count, and Genre.
- **Summary Statistics**: Generates statistical summaries to understand the distribution of numerical values (e.g., Mean Popularity, Max Vote Count).

### 2. Data Cleaning
- **Handling Nulls**: Identifies and removes rows with missing values to ensure data integrity.
- **Dropping Irrelevant Columns**: Removes columns that are not needed for this specific analysis (e.g., `Overview`, `Original_Language`, `Poster_Url`).
- **Data Type Conversion**: Converts `Release_Date` to a datetime object to extract the **Year**, facilitating time-series analysis.

### 3. Feature Engineering
- **Genre Processing**: The raw `Genre` column contains comma-separated strings (e.g., "Action, Adventure"). The analysis:
    1. Splits these strings into lists.
    2. "Explodes" the lists so that each genre gets its own row.
    3. Casts the result to a Categorical type for efficient memory usage and analysis.
- **Vote Categorization**: Implements a custom function `categorize_col()` to bin `Vote_Average` into qualitative categories:
    - **Popular**
    - **Average**
    - **Below Average**
    - **Not Popular**

### 4. Data Visualization & Insights
- **Genre Distribution**: Uses `Seaborn` to visualize which genres are most common in the dataset (Finding: Drama is the most frequent).
- **Vote Analysis**: Visualizes the distribution of vote categories.
- **Release Trends**: plots the number of movies released over different years.
- **Popularity Extremes**: Identifies and displays the movies with the highest and lowest popularity scores (e.g., *Spider-Man: No Way Home*).

## 💻 Tech Stack
- **Python**: Core programming language.
- **Pandas**: For data manipulation and aggregation.
- **NumPy**: For numerical operations.
- **Seaborn & Matplotlib**: For creating static and interactive visualizations.

## 🚀 How to Run
1. Ensure you have the dataset `mymoviedb.csv` in the same directory.
2. Install dependencies:
   ```bash
   pip install pandas numpy seaborn matplotlib
   ```
3. Open and run the Jupyter Notebook:
   ```bash
   jupyter notebook anaysis.ipynb
   ```

---
*Created by Bashar*
