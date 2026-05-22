🧹 Data Cleaning & Reporting Automation 

📌 Project :

This project automates the entire data cleaning and reporting workflow
using Python. Raw, messy data is loaded, automatically cleaned, and
transformed into professional visual reports and a clean Excel file 
without any manual effort.

The project uses the Titanic Dataset as a real-world example that
contains missing values, duplicates, outliers, and inconsistent data types 
making it a perfect dataset to demonstrate data preprocessing and
automation skills.

| Detail              | Info                                      |
|---------------------|-------------------------------------------|
| Dataset Used        | Titanic Dataset                           |
| Total Rows          | 891                                       |
| Total Columns       | 12                                        |
| Environment Used    | Google Colab                              |
| Output Files        | titanic_cleaned.xlsx, titanic_report.png  |

🚀 Features :
- ✅ Automatic detection and removal of duplicate rows
- ✅ Smart missing value handling using median and mode strategies
- ✅ Outlier detection and removal using IQR method
- ✅ Column name standardization — lowercase, no spaces
- ✅ Data type correction for categorical columns
- ✅ 5 Visual Charts generated automatically
- ✅ Cleaned data exported to Excel (.xlsx)
- ✅ Full visual report saved as PNG image
- ✅ One-click download of output files in Google Colab
- ✅ Fully reusable pipeline for any similar dataset

 🛠️ Technologies Used :

| Technology   | Purpose                                    |
|--------------|--------------------------------------------|
| Python 3     | Core programming language                  |
| Pandas       | Data loading, cleaning, manipulation       |
| NumPy        | Numerical operations and outlier detection |
| Matplotlib   | Chart generation and report saving         |
| Seaborn      | Advanced statistical visualizations        |
| OpenPyXL     | Exporting cleaned data to Excel            |
| Google Colab | Cloud-based notebook environment           |

 🔄 Workflow Flowchart

```
START
  │
  ▼
Load Dataset from URL
  │   └── Titanic CSV loaded directly using Pandas read_csv
  │
  ▼
Explore Raw Data
  │   ├── Check Shape and Info
  │   ├── Check Missing Values
  │   ├── Check Duplicates
  │   └── Check Basic Statistics
  │
  ▼
Data Cleaning
  │   ├── Remove Duplicate Rows
  │   ├── Fill Age Column       →  Median Value
  │   ├── Fill Embarked Column  →  Mode Value
  │   ├── Drop Cabin Column     →  77% Missing
  │   ├── Standardize Column Names (lowercase)
  │   ├── Fix Data Types (Pclass, Survived → Category)
  │   └── Remove Outliers from Fare Column (IQR Method)
  │
  ▼
Generate Visual Reports
  │   ├── Chart 1  →  Survival Count Bar Chart
  │   ├── Chart 2  →  Age Distribution Histogram
  │   ├── Chart 3  →  Survival by Gender Chart
  │   ├── Chart 4  →  Correlation Heatmap
  │   └── Chart 5  →  Fare Boxplot by Passenger Class
  │
  ▼
Export Outputs
  │   ├── titanic_cleaned.xlsx   →  Clean dataset
  │   └── titanic_report.png    →  Visual report image
  │
  ▼
Download to Local Machine
  │   └── Using Google Colab files.download()
  │
  ▼
END
```
 📂 Project Structure

```
Data-Cleaning-Reporting-Automation/
│
├── Data_Cleaning_Automation.ipynb    # Main Google Colab Notebook
│
├── outputs/
│   ├── titanic_cleaned.xlsx          # Final cleaned dataset
│   └── titanic_report.png            # Automated visual report
│
└── README.md                         # Project documentation
```

---

📊 Output :

 Cleaned Dataset

```
Before Cleaning                   After Cleaning
─────────────────────────────────────────────────────────
  Total Rows       →  891           Cleaned Rows  →  820
  Missing (Age)    →  177           Missing       →  0
  Missing (Cabin)  →  687           Duplicates    →  0
  Duplicates       →  Yes           Outliers      →  Removed
  Column Names     →  Mixed Case    Column Names  →  lowercase
─────────────────────────────────────────────────────────
```

Visual Report — titanic_report.png

| Chart               | Type        | Description                               |
|---------------------|-------------|-------------------------------------------|
| Survival Count      | Bar Chart   | Survived vs Not Survived count            |
| Age Distribution    | Histogram   | Distribution of passenger ages            |
| Survival by Gender  | Grouped Bar | Male vs Female survival comparison        |
| Correlation Heatmap | Heatmap     | Relationships between numeric columns     |
| Fare Boxplot        | Box Plot    | Fare distribution across passenger classes|

 📚 Learning Outcomes

By completing this project, the following skills were developed:

```
✅  Loading real-world datasets directly from URL using Pandas
✅  Performing Exploratory Data Analysis (EDA) on raw data
✅  Handling missing values using Median and Mode strategies
✅  Detecting and removing outliers using the IQR method
✅  Standardizing and preprocessing messy real-world data
✅  Generating automated visual reports using Matplotlib and Seaborn
✅  Exporting cleaned data to professional Excel format
✅  Building a fully reusable data cleaning pipeline
```

 🎯 Conclusion :

This project demonstrates a complete end-to-end automated data cleaning
and reporting pipeline built using Python. Starting from raw, messy
Titanic data, the pipeline automatically detects and fixes all data quality
issues and produces professional visual reports and a clean Excel file.

