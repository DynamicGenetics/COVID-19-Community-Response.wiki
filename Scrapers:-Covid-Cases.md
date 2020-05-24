This is an overview of the code involved in the scraper (downloader) which obtains COVID case data from the PHW dashboard.

# Summary:
1. Get up-to-date data using phwScraper() method
2. Clean into format the data pipeline is expecting
3. Save data as csv (overwriting old data if necessary)

***

# Methods:

## `phw_scrape(output_path)`

**Description**

Downloads PHW dashboard data Excel file, saves to `output_path `as xlsx

**Parameters**

`output_path`= File path to raw data output location


## `area_code(laName)`

**Description**

Returns the area code for a local area when given the name used in the PHW statement

**Parameters**

`laName`= Local area name


## `clean_data(input_path, output_path)`

**Description**

Convert xlsx data into csv formatted to be consistent with the data pipeline is expecting (e.g., expected column names)

**Parameters**

`input_path`= File path to raw data location
`output_path`= File path to cleaned data output location