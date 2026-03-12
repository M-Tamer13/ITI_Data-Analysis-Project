# User Data Analysis

An exploratory data analysis of users retrieved from the DummyJSON API, conducted using Python, pandas, and Seaborn.

---

## Methodology

### Data Collection
Data was fetched directly from the DummyJSON REST API inside `Data Extraction.ipynb`, which returned 208 user records in JSON format. The response was parsed and flattened into a tabular structure using pandas, then exported locally as `users.csv`. Nested fields such as address information were automatically expanded into their own columns during this process. The `Analysis.ipynb` notebook loads directly from this CSV file.

### Data Exploration
Before analysis, the dataset was examined to understand its structure — including the number of rows and columns, the data type of each field, the presence of any missing values, and whether any duplicate records existed. No missing values or duplicates were found.

### Data Cleaning
As a precautionary measure, the age, height, and weight columns were checked for missing entries. Any gaps would have been filled using each column's mean value to preserve the full dataset without introducing bias.

The address field presented an additional challenge — rather than being stored as a proper nested object, it was loaded as a plain string that resembled a dictionary. This meant it could not be accessed directly. To resolve this, a parsing function was applied across every row to convert each address string into an actual dictionary, from which the city name was then extracted into its own dedicated column. Where parsing failed or the city field was absent, the value was recorded as Unknown.


### Visualizations
All charts were produced using Seaborn with a consistent white-grid theme applied across the project. Each plot was saved to the `plots/` directory as a PNG file for reference.

---

## Findings

### 1. Average Age of Users
The average age across all users is approximately **33 years**. The dataset spans a broad age range from the mid-teens to the mid-sixties, indicating a diverse user base rather than one concentrated in a particular life stage.

### 2. Average Age by Gender
When broken down by gender, the averages are close but not identical. Female users average around **31 years**, while male users average around **34 years**. The narrow gap suggests that age is distributed fairly evenly across genders in this dataset.

### 3. Number of Users per Gender
The dataset contains approximately **102 male** and **106 female** users, reflecting a near-equal gender split. This balance means gender-based comparisons are reliable and not skewed by an imbalanced sample.

### 4. Top 10 Cities by Number of Users
**Phoenix** is the most represented city with 17 users, followed by **Dallas** with 15 and **Jacksonville** and **Los Angeles** tied at 14 each. **Seattle** ranks fifth with 12 users, while **San Jose**, **Charlotte**, **Philadelphia**, **Chicago**, and **Columbus** each account for 11 users. The distribution suggests a moderate concentration in a handful of major cities, though no single city overwhelmingly dominates the dataset.

### 5. Average Height and Weight
The average height across all users is approximately **176 cm**, and the average weight is approximately **75 kg**. These figures align closely with general population averages for a mixed-gender adult group.

### 6. Relationship Between Age and Height/Weight
Both scatter plots show no discernible pattern between age and physical measurements. In the Age vs Weight chart, weight values ranging from roughly 50 kg to 100 kg appear distributed evenly across all age groups, with no tendency to increase or decrease as age rises. The same holds for Age vs Height, where heights between approximately 150 cm and 200 cm are scattered uniformly across the age range. In both plots, male and female users overlap considerably with no gender-specific trend emerging. This confirms that age has no meaningful influence on either height or weight within this dataset.


---

## Visualizations Summary

| Plot | Chart Type | Description |
|------|------------|-------------|
| plot1_avg_age_by_gender.png | Bar chart | Compares average age between genders |
| plot2_users_per_gender.png | Bar chart | Displays the number of users per gender |
| plot3_top_cities.png | Horizontal bar chart | Ranks the top 10 cities by user count |
| plot4_height_weight_distribution.png | Distribution plot | Shows the spread of height and weight across users |
| plot5_age_vs_height.png | Scatter plot | Explores the relationship between age and height |
| plot6_age_vs_weight.png | Scatter plot | Explores the relationship between age and weight |

---

## Tools and Libraries

| Library | Purpose |
|---------|---------|
| pandas | Data loading, cleaning, and aggregation |
| requests | Retrieving data from the API |
| seaborn | Statistical data visualization |
| matplotlib | Plot rendering and export |
| jupyter | Interactive notebook environment |

---

## Data Source

[DummyJSON](https://dummyjson.com/users?limit=100) — an open REST API providing realistic fake data for development and testing purposes.
