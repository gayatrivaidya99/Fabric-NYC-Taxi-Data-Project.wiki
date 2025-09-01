01. Code used in Pipeline: pl_stg_processing_nyctaxi
Malvik Vaghadia edited this page on Aug 19, 2024 · [12 revisions](https://github.com/malvik01/Fabric-NYC-Taxi-Data-Project/wiki/01.-Code-used-in-Pipeline:-pl_stg_processing_nyctaxi/_history)
Overall Pipeline
Screenshot 2024-07-27 at 13 50 23
Latest Processed Data
For the Script Activity “Latest Processed Data”

select top 1 
latest_processed_pickup 
from metadata.processing_log 
where table_processed = 'staging_nyctaxi_yellow'
order by latest_processed_pickup desc;
v_date
Pipeline expression for v_date Set Variable activity

@formatDateTime(addToTime(activity('Latest Processed Date').output.resultSets[0].rows[0].latest_processed_pickup, 1, 'Month'), 'yyyy-MM')
Copy to Staging

Pre Copy Script

Screenshot 2024-07-27 at 13 22 39
v_end_date
Pipeline expression for v_end_date Set Variable activity

@addToTime(concat(variables('v_date'), '-01'),1,'Month')
SP Removing Outlier Dates
For the Stored Procedure Activity “SP Removing Outlier Dates”.

Create the Stored Procedure stg.data_cleaning_stg in the Data Warehouse using the code below.

create procedure stg.data_cleaning_stg
@end_date datetime2,
@start_date datetime2
as
delete from stg.nyctaxi_yellow where tpep_pickup_datetime < @start_date or tpep_pickup_datetime > @end_date;
Screenshot 2024-07-27 at 13 26 43
SP Loading Staging Metadata
For the Stored Procedure Activity “SP Loading Staging Metadata”.

Code to create the metadata.processing_log table.

create schema metadata;

create table metadata.processing_log
(
	pipeline_run_id varchar(255), 
	table_processed varchar(255), 
	rows_processed INT, 
	latest_processed_pickup datetime2(6),
	processed_datetime datetime2(6)
);
Created the Stored Procedure metadata.insert_staging_metadata in the Data Warehouse using the code below.

CREATE PROCEDURE metadata.insert_staging_metadata
    @pipeline_run_id VARCHAR(255),
    @table_name VARCHAR(255),
    @processed_date DATETIME2
AS
    INSERT INTO metadata.processing_log (pipeline_run_id, table_processed, rows_processed, latest_processed_pickup, processed_datetime)
    SELECT
        @pipeline_run_id AS pipeline_id,
        @table_name AS table_processed,
        COUNT(*) AS rows_processed,
        MAX(tpep_pickup_datetime) AS latest_processed_pickup,
        @processed_date AS processed_datetime
    FROM stg.nyctaxi_yellow;
Screenshot 2024-07-27 at 13 26 01



