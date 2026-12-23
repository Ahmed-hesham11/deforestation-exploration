# Deforestation Exploration

SQL analysis of how forest area changed around the world between 1990 and 2016. The project was built as a data analysis exercise for a fictional non-profit, ForestQuery, and it answers questions about the global, regional and country-level picture of forest loss and forest share of land area.

**Stack:** SQL (PostgreSQL syntax), CSV data, draw.io for the entity-relationship diagram

## What the analysis covers

1. Create a view called forestation that joins the forest area, land area and regions tables by country code and year, and adds the percentage of land area that is forest. The forest area is in square kilometres and the land area is in square miles, so the calculation converts units (1 sq mi = 2.59 sq km).
2. Global situation: total forest area in 1990 and 2016, the change, and the percent change.
3. Regional outlook: percent forest by region in 1990 and 2016, and which regions lost forest.
4. Country-level detail: the five countries with the largest absolute and percent decreases, quartile grouping by percent forest, and comparison with the United States.

## Project structure

- Data/: the source CSV files (forest area, land area, regional groupings and the combined forestation table)
- Scripts/: SQL files
  - Create table.sql: creates the forestation table
  - Create a View called "forestation".sql: builds the joined view
  - global_situation.sql, REGIONAL OUTLOOK.sql, COUNTRY-LEVEL DETAIL.sql: the queries for each report section
- ERD/ForestQuery.drawio: the entity-relationship diagram

## How to run

1. Create a PostgreSQL database.
2. Run Scripts/Create table.sql, then load the CSV files in Data/ into the matching tables. Check the column order before loading.
3. Run the view script and then the query scripts in Scripts/.

## Author

Ahmed Hesham · [GitHub](https://github.com/Ahmed-hesham11) · [LinkedIn](https://www.linkedin.com/in/ahmed-hesham-76a29a285/)
