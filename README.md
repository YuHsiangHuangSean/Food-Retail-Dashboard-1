# Food Retail Dashboard - What is Really Happening in Supermarkets

[Latest progress (Tableau Public Dashboard) →](https://public.tableau.com/app/profile/sean.huang2967/viz/FoodRetailThroughConsumersEyes-WIP/Packagedproducts-DatasetOverview)

## Project overview
#OpenFoodFacts #DataAnalytics #ELTPipeline #DataVisualization #FoodPrices #FoodSustainability #OpenData #BigQuery #dbt

Open Food Facts is a free, open, and collaborative database of food products from around the world, built primarily on product and pricing data submitted by consumers through various channels.

The database offers a unique perspective on what is happening in supermarkets: which products are available across different markets, how prices vary and change over time, and the health and environmental characteristics of those products.

This dashboard aims to transform this data into actionable insights into food markets and consumption. It explores trends in food prices, the availability and affordability of healthier and more environmentally friendly products, and how rising living costs have influenced these dimensions over time.

## Data source
Over 340 thousand [price data from Open Food Facts](https://prices.openfoodfacts.org/), available under the Open Database License. Loaded from [Hugging Face](https://huggingface.co/datasets/openfoodfacts/open-prices).

Currency exchange rate data from [European Central Bank Data Portal](https://data.ecb.europa.eu/help/api/overview).

Food groups from [Open Food Facts Server GitHub Repo](https://github.com/openfoodfacts/openfoodfacts-server/blob/main/taxonomies/food_groups.txt). The relationship between food groups and category tags from [Open Food Facts Prices Exploration GitHub Repo](https://github.com/openfoodfacts/open-prices-exploration)

## ELT workflow
1. Datasets are downloaded from Hugging Face and loaded into BigQuery. Further transformation and validation are managed using dbt Core (Done).

    Transformation workflow (tests not included):
<img width="800" height="121" alt="data transformation workflow" src="https://github.com/user-attachments/assets/0d4dd4af-cd19-4c58-91ee-7d5fc7d8a95a" />

2. Data quality tests are applied to raw data to identify missing values, duplicates, and inconsistencies (Done).

3. Datasets are cleaned based on data quality issues identified in the previous tests (Done).

4. Datasets are transformed into a dashboard-ready relational data model (Done).

5. Trends in food prices across time, markets, and health and environmental characteristics are visualized using Tableau (Done).

6. Insights are generated from the dashboard (WIP).

## Automation
1. The data pipeline from raw data in Hugging Face to an interactive Tableau dashboard is automated using GitHub Actions on a weekly/monthly update schedule (WIP).

## Dashboard screenshots

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/6225340b-ee1d-4161-abd2-7f9ef5bed629" />

<img width="801" height="517" alt="image" src="https://github.com/user-attachments/assets/c65a1e32-a8dd-46cc-92a0-da8eee68f9c6" />




