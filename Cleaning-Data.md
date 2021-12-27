For cleaning data, the CSV files are imported to BigQuery since the dataset was too large to load quickly in MySQL workbench.

### Making the Format of Station ID Consistent

The data type of start_station_id and end_station_id of November 2020 were found to be different from that of the rest of the months. These fields are automatically assigned as integers while those of other months are assigned as strings. A <a href="https://console.cloud.google.com/bigquery?sq=8163809308:a5bb0d76b0cd4535b0082ff00377eb3a" target="_blank">query</a> was run to cast integer to string since BigQuery does not support changing the data type of fields.

### Combining Datasets

Once this was successful, a <a href="https://console.cloud.google.com/bigquery?sq=8163809308:a1f7f47106474008b062eedb3f0a0239" target="_blank">query</a> was run to unite the data of all the months. The number of records in the resulting table corresponds to the sum of records in all the CSV files, thus confirming that the query was successful. The resulting table contains 5,378,834 rows of data. Note that this query result still contains null and duplicate values. Further cleaning is necessary for analysis. 

