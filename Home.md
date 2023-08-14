# **Milestone 1**

Dataset chosen: [Link to dataset](https://www.kaggle.com/datasets/shibumohapatra/house-price)

**File:**
[cs61FinalDataset.csv](https://github.com/sofiapjayaswal/cs61/files/12166481/cs61FinalDataset.csv)

**Example Questions**
1. Does ocean proximity or total rooms/bedrooms play a more significant role in the house value? Or are ocean proximity and total rooms/bedrooms directly related (are bigger houses located closer by the ocean)?

2. In comparing the age of houses and total rooms, what relationship can we draw between the decade houses are built versus the size of the building?

3. What conclusions can we draw in analyzing total rooms and bedrooms, number of households on the block, and median income? Does this show that richer neighborhoods have less houses because they are larger?

4. What is the average population density (households per person) of blocks in California? Do more wealthy neighborhoods have a lower population density?

# **Milestone 2**

**ERD screenshot:**
<img width="955" alt="Screenshot 2023-08-06 at 10 05 44 PM" src="https://github.com/sofiapjayaswal/cs61/assets/98844602/a7d703e8-dd5d-47d7-bd65-a005c8d1fb0c">

**[Link to .mwb file (in repository)](https://github.com/sofiapjayaswal/cs61/blob/main/CS61_ERD_final_proj.mwb)**

**[Link to Database Build Plan](https://docs.google.com/document/d/1KPR8x_DBeQ9ceZjI3WD39Y_bEyNVy_VtZFfkqS-1o1I/edit?usp=sharing)**

# Milestone 3

## Task 1: Create schema of the database (DDL)
[Link to script](https://github.com/sofiapjayaswal/cs61/blob/main/milestone3_create_schema.sql)

Screenshots:

<img width="216" alt="Screenshot 2023-08-13 at 10 34 27 PM" src="https://github.com/sofiapjayaswal/cs61/assets/98844602/0d004564-024a-4019-91af-60e2deff7955">

<img width="876" alt="Screenshot 2023-08-13 at 10 38 32 PM" src="https://github.com/sofiapjayaswal/cs61/assets/98844602/c61273fa-091f-40a3-ac42-c66d60a37148">

## Task 2: Import data into database
[Link to script](https://github.com/sofiapjayaswal/cs61/blob/main/add_data_to_tables.sql)

Our first step in constructing our database was downloading the csv from the Kaggle, the online database site we used. Next, we cleaned up the dataset in excel. We filled in missing values (which were present in the total_bedrooms column) by taking the mean of the rest of the column. From there, we uploaded the entire csv to mySQL using the command `LOAD DATA LOCAL INFILE + the path to the csv`. We had initially attempted to decompose the data into individual csv files prior to uploading them to mySQL, however we encountered errors regarding key creation and data population. From there, we used queries with INSERT statements to insert data from the main table to smaller subtables. After all the data was distributed properly into the proper tables holding the correct attributes, we dropped the main table which had been holding the entire dataset. We added auto incremented attribute called `block_id` which functions as the primary key in every table.   

Our first step in importing data was decomposing our data into the individual tables that we listed in our ERD (also seen above) and creating a separate Excel sheet for each. Next, we cleaned up the data by replacing missing values in the total_bedrooms with the mean of the values in the column because that is how the provider of the data on Kaggle recommends to do. Then using load data in file and setting configurations correct to allow access to local files, we imported the individual csv files into each table that we had created in the previous task.

## Task 3: Execute SQL Queries

**Question:** What is the average population density (households per person) of blocks in California? Do more wealthy neighborhoods have a lower population density?

**Query:**

<img width="842" alt="Screenshot 2023-08-13 at 10 56 07 PM" src="https://github.com/sofiapjayaswal/cs61/assets/98844602/0dbcf9df-5007-40d8-86e3-56c26756f5ff">

**Results:**

<img width="471" alt="Screenshot 2023-08-13 at 10 56 30 PM" src="https://github.com/sofiapjayaswal/cs61/assets/98844602/355d8986-1178-43d5-9542-f51584a34f70">

These results do not indicate a clear correlation between population density (determined by households divided by population) and wealth in California blocks. As the median income decreases, no clear trend can be observed in population density increasing. That said, one can see at times that slightly higher population densities can be found with blocks with a lower median income.

