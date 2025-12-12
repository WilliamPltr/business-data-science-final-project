# Data Science Salary Segmentation Project

This project analyzes salary determinants for data science positions, predicts expected compensation, segments job roles, and visualizes job families to improve HR compensation strategy and hiring decisions.

## Authors

**Yassine ERRAJI** & **William PELTIER**

Final project for **Business Data Science IDSI51005** taught by **Pr. Hassan AMRAOUI**.

## Repository Structure

```
.
├── Final_Project_Data_Science_Salary_Segmentation.ipynb  # Main Jupyter notebook
├── Glassdoor_Salary.csv                                  # Input dataset
├── requirements.txt                                      # Python dependencies
├── README.md                                            # This file
├── main_report.pdf                                      # Project report
└── Outputs/                                             # Generated visualizations
    ├── elbow_method.png
    ├── pca_projection.png
    ├── salary_by_role.png
    ├── salary_by_state.png
    └── skill_prevalence.png
```

## Input

The project uses the `Glassdoor_Salary.csv` dataset, which contains information about data science job postings from Glassdoor, including:
- Job titles and descriptions
- Salary estimates
- Company information (rating, size, location, industry)
- Required technical skills (Python, R, Spark, AWS, Excel)

## How to Execute

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

3. **Open and run the notebook:**
   - Open `Final_Project_Data_Science_Salary_Segmentation.ipynb`
   - Execute all cells sequentially (Cell → Run All)

4. **View outputs:**
   - Generated visualizations will be saved in the `Outputs/` directory
   - Results and analysis are displayed within the notebook cells

## What This Project Does

This project performs comprehensive analysis of data science job salaries using regression models to predict compensation, clustering techniques to segment job roles into meaningful families, and dimensionality reduction (PCA) to visualize job similarities. The analysis helps identify key salary determinants and provides insights for HR compensation strategies and hiring decisions.

