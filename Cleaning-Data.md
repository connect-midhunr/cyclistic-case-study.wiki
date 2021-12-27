For cleaning data, the CSV files are imported to BigQuery since the dataset was too large to load quickly in MySQL workbench.

### Making the Format of Station ID Consistent

The data type of start_station_id and end_station_id of November 2020 were found to be different from that of the rest of the months. These fields are automatically assigned as integers while those of other months are assigned as strings. A <a href="https://console.cloud.google.com/bigquery?sq=8163809308:a5bb0d76b0cd4535b0082ff00377eb3a" target="_blank">query</a> was run to cast integer to string since BigQuery does not support changing the data type of fields.

### Combining Datasets

Once this was successful, a <a href="https://console.cloud.google.com/bigquery?sq=8163809308:a1f7f47106474008b062eedb3f0a0239" target="_blank">query</a> was run to unite the data of all the months. The number of records in the resulting table corresponds to the sum of records in all the CSV files, thus confirming that the query was successful. The resulting table contains 5,378,834 rows of data. Note that this query result still contains null and duplicate values. Further cleaning is necessary for analysis. 

### Removing Duplicate ride_id and Inconsistent Dates

Another <a href="https://console.cloud.google.com/bigquery?sq=8163809308:ec3d2f587a754ecf89cca084a679f492" target="_blank">query</a> was executed to determine whether any ride_id is repeating and found that 209 records have duplicate ride_id due to some data entry errors that lead to ride ending time being earlier than ride starting time in the dataset for December 2020. After further inspection, the same inconsistency was found in 139 records. A <a href="https://console.cloud.google.com/bigquery?sq=8163809308:c4ba70143c72407f96eac0b4a9b7ca95" target="_blank">query</a> was run to remove these records and the resulting table contains 5,376,953 rows of data.

### Removing Trips to Repair Shop

Several docking station data inconsistencies have to be eliminated to get cleaner data. The records of trips to and from the repair shop can be removed as they do not represent customer usage. A <a href="https://console.cloud.google.com/bigquery?sq=8163809308:a457786fa22842239fcd40e040e296ee" target="_blank">query</a> was run to execute this operation which resulted in a table containing 5,375,907 records.

### Replacing Null Values in Docking Station Name using Station ID

Multiple station names are associated with a single station ID and also some station names have multiple station IDs. Thus station ID and names are found to be unreliable. They are also purposeless during the data analysis stage and must therefore anyway be eliminated later in the cleaning process. But the station IDs associated with a single station are quite useful for replacing null values in the station name field with valid names and station names can be used to make the station coordinates consistent. 

A <a href="https://console.cloud.google.com/bigquery?sq=55822055480:5662acdb829c4bf4843c620d1af830b1" target="_blank">query</a> was executed to check whether the duplication of station ID can be avoided and if the multiple stations under the same ID are at the same geographical coordinates. After a detailed examination of the resulting table, it was found that some of them have the same station names with variations. A <a href="https://console.cloud.google.com/bigquery?sq=55822055480:ff8610229705411aaa406696fc9c9915" target="_blank">query</a> was run to eliminate this error and replace null values. 

### Replacing Null Values in Docking Station Name using Station Coordinates

Now replacing null values with valid values is only possible with the use of station coordinates. But here also multiple stations are associated with the same coordinates. So only the coordinates associated with a single station can be used to replace null values with valid ones. A <a href="https://console.cloud.google.com/bigquery?sq=8163809308:d9821c24f59e44458dfbd61c6c19e225" target="_blank">query</a> was run to achieve this.

But still, 636,732 rows of data where both start and end station names have null values since these rows also have null coordinates for both start and end stations. However, there are no rows where any one of them has a null value. 

### Making Station Coordinates Consistent

Latitude and longitude values differ slightly for the same station due to the accuracy and precision of the geo-trackers and this inconsistency has to be removed for convenient visualization. This can be done by executing a <a href="https://console.cloud.google.com/bigquery?sq=8163809308:da7a42c1ca4c4633b9a2e165a1d42eb5" target="_blank">query</a> to replace the coordinates in the table with the average value of coordinates corresponding to each station rounded to four decimal places.

### Removing Unwanted Columns and Adding New Columns

As mentioned previously, station IDs and names are not necessary for analysis and therefore they need to be removed from the table. Furthermore, new columns for trip duration, hour of the day, day of the week and month are needed for easier analysis. A <a href="https://console.cloud.google.com/bigquery?sq=8163809308:cf9cb4c4ae18402cb4873a8089472964" target="_blank">query</a> is executed to facilitate this requirement. Distance of each trip would not be included since for 88% of all rides, the ride ends at the same station from where it has started.

The resulting table still contains some records with null values for station coordinates, accounting for approximately 12% of the whole data. This wouldn’t cause a major issue during analysis since we still have 4,739,175 records of data with valid coordinates and also 5,375,907 records of other major parameters.