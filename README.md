# AWS ETL with S3, Glue and Athena

A guided AWS Academy lab from my Cloud Computing coursework at Northwest Vista College. This lab introduced storing CSV data in Amazon S3 and querying it with Amazon Athena.

## What I practiced

- Uploaded two CSV files to S3 and verified the upload succeeded.
- Ran a SQL query in Athena against a cataloged CSV table.
- Filtered results and limited the output to 100 rows.

## How the services fit together

- **Amazon S3** stores the CSV files.
- **AWS Glue Data Catalog** can store table metadata that Athena uses to interpret the files.
- **Amazon Athena** lets you query the data using SQL.

The screenshots document the S3 upload and successful Athena query. Glue configuration and any separate data transformation steps are not shown in the saved evidence.

## Example query

```sql
SELECT *
FROM "athenaquery-db"."people_1000_csv"
WHERE "sex" = 'Female'
LIMIT 100;
```

## Lab evidence

### S3 CSV upload

![Successful upload of two CSV files](s3-csv-upload.png)

### Athena query

![Completed Athena query](athena-query.png)

## What I learned

I practiced moving from file storage to SQL analysis in AWS and seeing how a cataloged table can be queried with Athena. I also learned the value of checking upload and query status at each step.

The screenshots are cropped and redacted to remove account details and individual data records.
