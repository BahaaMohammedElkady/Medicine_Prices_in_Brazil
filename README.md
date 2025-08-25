# Analysis of Medicine Prices in Brazil

## Project Overview

This project performs an exploratory data analysis (EDA) on a dataset of medicine prices in Brazil. The data was released by the Brazilian government and contains information on over 50,000 different medicines, including their prices, types, and other variables. The goal of this analysis is to uncover insights into the Brazilian pharmaceutical market.

The entire analysis is contained within the `Medicine_Prices_in_Brazil.ipynb` Jupyter notebook.

## Dataset

The dataset used for this analysis is `Datasets/medicine_prices_brazil.csv`. It contains the following columns:

*   `company_id`
*   `company_name`
*   `medicine_id`
*   `product_name`
*   `presentation_description`
*   `cas_number`
*   `substance_name`
*   `product_type`
*   `tax_criteria`
*   `hospital_exclusive`
*   `government_discount`
*   `tax_imunity`
*   `max_price`

## Analysis Steps

The analysis in the notebook follows these steps:

1.  **Data Loading:** The dataset is loaded into a pandas DataFrame.
2.  **Data Inspection:** The structure of the data is examined, including its dimensions, column names, data types, and missing values.
3.  **Data Cleaning:** Missing values are handled, and the `max_price` column is converted to a numeric type for analysis.
4.  **Exploratory Data Analysis (EDA):** The data is explored to answer several key questions through visualizations:
    *   What is the distribution of medicine prices?
    *   Who are the top 10 companies by the number of medicines they produce?
    *   What are the top 10 most expensive medicines?
    *   Is there a relationship between `tax_criteria` and `max_price`?
    *   What is the distribution of `product_type`?
    *   How many medicines are `hospital_exclusive`?
5.  **Conclusion:** The notebook concludes with a summary of key insights and suggests actionable steps for further analysis.

## Key Insights

*   **Price Skewness:** The market has a large number of affordable medicines and a few very expensive ones.
*   **Market Concentration:** A few large companies dominate the market in terms of the number of products.
*   **Taxation Impact:** The 'Lista Negativa' tax criterion is associated with higher-priced medicines.
*   **Product Diversity:** Product type 1.0 is the most common.
*   **Hospital vs. Retail:** A large portion of medicines are available in the retail market.

## How to Run the Project

1.  Ensure you have Python and Jupyter Notebook installed.
2.  Install the required libraries:
    ```bash
    pip install pandas matplotlib seaborn
    ```
3.  Clone this repository.
4.  Open and run the `Medicine_Prices_in_Brazil.ipynb` notebook in a Jupyter environment.
