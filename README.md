# IBM SpaceX Falcon 9 First Stage Landing Prediction

IBM Applied Data Science Capstone Project

This project explores SpaceX Falcon 9 launch data and uses data science
and machine learning techniques to predict whether the Falcon 9 first
stage will land successfully. Booster recovery and reuse can help reduce
launch costs.

## Project Objectives

-   Collect Falcon 9 launch data using the SpaceX API.
-   Gather supplementary launch information through web scraping.
-   Clean, transform, and prepare the dataset for analysis.
-   Explore factors related to first-stage landing success.
-   Analyze launch data using Python visualizations and SQL.
-   Explore launch-site locations using interactive maps.
-   Train and evaluate classification models to predict landing
    outcomes.

## Project Workflow

1.  **Data Collection** --- Retrieve launch records and related
    information from the SpaceX API.
2.  **Web Scraping** --- Collect supplementary Falcon 9 launch details
    from Wikipedia.
3.  **Data Wrangling** --- Clean missing values, select useful features,
    and prepare the dataset.
4.  **Exploratory Data Analysis (EDA)** --- Examine launch outcomes,
    payload mass, flight number, orbit, and launch site.
5.  **SQL Analysis** --- Query the dataset to investigate launch
    patterns and outcomes.
6.  **Launch-Site Analysis** --- Use Folium maps to visualize launch
    sites and geographic context.
7.  **Machine Learning** --- Train and evaluate classification models.

## Notebooks

  ---------------------------------------------------------------------------------------
  Notebook                                            Purpose
  --------------------------------------------------- -----------------------------------
  `jupyter-labs-spacex-data-collection-api.ipynb`     Collect launch data using the
                                                      SpaceX API

  `jupyter-labs-webscraping.ipynb`                    Extract launch information through
                                                      web scraping

  `labs-jupyter-spacex-Data wrangling.ipynb`          Clean and prepare data for analysis

  `jupyter-labs-eda-sql-coursera_sqllite.ipynb`       Perform exploratory analysis using
                                                      SQL

  `edadataviz.ipynb`                                  Create exploratory data
                                                      visualizations

  `lab_jupyter_launch_site_location.ipynb`            Explore launch sites using Folium
                                                      maps

  `SpaceX_Machine Learning Prediction_Part_5.ipynb`   Build and evaluate
                                                      landing-prediction classification
                                                      models
  ---------------------------------------------------------------------------------------

## Machine Learning Results

The notebook experiments include Logistic Regression, Decision Tree,
Support Vector Machine (SVM), and K-Nearest Neighbors (KNN).

Results recorded from the project runs:

  Model / Experiment                                   Result
  -------------------------------------------------- --------
  Logistic Regression test accuracy                    83.33%
  Decision Tree direct test accuracy                   88.89%
  Decision Tree GridSearchCV best validation score     87.50%
  SVM GridSearchCV best validation score               83.33%
  KNN GridSearchCV best validation score               66.43%

**Note:** Validation scores and test-set accuracy are different measures
and should not be compared as if they were the same. Results may vary if
the notebook, data, random split, or parameters change. These values
reflect the runs recorded during this project.

## Tools and Technologies

-   Python
-   Jupyter Notebook
-   Pandas and NumPy
-   Matplotlib and Seaborn
-   Scikit-learn
-   SQL / SQLite
-   BeautifulSoup and Requests
-   Folium
-   Plotly and Dash (interactive visualization topics covered in the
    project)

## Key Takeaways

-   Launch outcomes can be explored through features such as flight
    number, payload mass, orbit, launch site, and booster-related
    attributes.
-   Data cleaning and feature preparation are essential before model
    training.
-   Classification models can estimate landing outcomes, but performance
    must be assessed carefully using validation and test data.
-   Historical dataset results are useful for learning and analysis;
    they do not guarantee future launch outcomes.

## Final Presentation

The final capstone presentation PDF is available in this repository:

[IBM SpaceX Falcon 9 Capstone Final
Presentation](IBM_SpaceX_Falcon9_Capstone_Final_Presentation.pdf)

## Repository

[View this project on
GitHub](https://github.com/RkG38/IBM-SpaceX-Falcon-9-Data-Science-Capstone-Project)

## Author

**Rabindra Kumar Senapati**

IBM Applied Data Science Capstone --- SpaceX Falcon 9 First Stage
Landing Prediction
