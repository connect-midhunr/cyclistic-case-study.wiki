The dataset consists of Cyclistic’s historical trip data from November 2020 to October 2021, stored as 12 CSV files, one for each month. The data has been made available by Motivate International Inc. under this license. Each file contains 13 fields:

* **ride_id:** Unique ID for each ride taken by the customer
* **rideable_type:** Type of bicycle among classic_bike, dock_bike and electric_bike
* **started_at:** Time at which the ride started
* **ended_at:** Time at which the ride ended
* **start_station_name:** Station at which the ride started
* **start_station_id:** The ID of the station at which the ride started
* **end_station_name:** Station at which the ride ended
* **end_station_id:** The ID of the station at which the ride ended
* **start_lat:** The latitude of the station at which the ride started
* **start_lng:** The longitude of the station at which the ride started
* **end_lat:** The latitude of the station at which the ride ended
* **end_lng:** The longitude of the station at which the ride ended
* **member_casual:** Type of user among member or casual

Initial examination of the dataset by utilizing filters in Microsoft Excel reveals multiple null values and also inconsistencies in naming and formatting, thus making data cleaning the next step towards effective analysis.  Apart from data cleaning, CSV files need to be merged and new fields must be created by manipulating the existing ones in a way that makes analysis and visualization more convenient.
