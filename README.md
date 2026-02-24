🚓 Montgomery County Crime Data Analysis and Trend Exploration

📌 Project Overview
This project focuses on processing and analyzing five years (2018–2022) of crime records from Montgomery County. The raw dataset is complex and requires significant cleaning and transformation. The primary objective is to identify key crime trends, patterns, and hotspots to provide actionable insights for local law enforcement and government agencies, ultimately aiding in the mitigation of future crime rates.

📊 Dataset
Source: Montgomery County Public Safety Data
Size: Initially contains 306,094 incident records and 30 features.
Key Features:
Temporal Data: Dispatch Date/Time, Start Date/Time.
Location Data: Police District, City, Latitude, Longitude, Street Name.
Crime Details: Offence Code, NIBRS Code, Victims, Crime Main Category, and Subcategories.

🛠️ Technologies & Libraries Used

Python 3
Pandas - Data manipulation, cleaning, and feature engineering
NumPy - Numerical computations
Matplotlib & Seaborn - Data visualization and trend mapping

🚀 Workflow & Methodology

Data Loading & Initial Assessment: * Handled memory warnings and inspected data structures, duplicates, and missing values.
Data Cleaning: * Missing Values: Dropped columns with excessive missing data (e.g., Street Prefix at 95%, Street Suffix at 98%, and End_Date_Time).
Imputation: Filled missing City and Block Address values using logical mappings from related columns (Police District Number and Street Name).
Redundancy & Noise Removal: Dropped redundant columns like Location, filtered out non-crime entries ("Not a Crime"), and removed rows with invalid geospatial coordinates (Latitude/Longitude = 0).

Feature Engineering:
Temporal Extraction: Extracted Year, Month, Hour, and DayOfWeek from the Start_Date_Time column.
Seasonality: Created a new Season column mapping months to Winter, Spring, Summer, and Autumn.
Text Standardization: Consolidated and simplified complex crime subcategories into unified labels (e.g., categorizing various descriptions into "Drug", "Theft", "Sex", "Assault", "Vandalism", etc.).

Exploratory Data Analysis (EDA):
Investigated longitudinal trends across the 5-year span.
Analyzed seasonal distributions of criminal activity.

💡 Key Insights

Yearly Decline in Crime: The exploratory analysis reveals a steady year-over-year decrease in total reported crimes between 2018 and 2022. Incidents dropped significantly from 53,522 cases in 2018 down to 23,174 cases in 2022.
Seasonal Patterns: Crime rates exhibit clear seasonal fluctuations, with the highest volume of incidents occurring during the Spring (58,195) and Summer (54,241), while the lowest volume occurs in the Autumn (47,129).

⚙️ How to Run the Notebook

Clone this repository to your local machine.
Ensure you have Jupyter Notebook or JupyterLab installed.
Install the required dependencies:

pip install pandas numpy matplotlib seaborn

Extract the Crime_Dataset.zip file so that the CSV is in the same directory as the notebook.
Open crime data analysis and trend exploration.ipynb and run the cells sequentially to reproduce the cleaning process and visualizations.
