## Project Architecture
![architecture](https://github.com/user-attachments/assets/2b37363e-5845-48e1-971f-72a41f0243c4)
## Project Mind-map
 <img width="3981" height="6338" alt="Project-mindmappin" src="https://github.com/user-attachments/assets/1cc2be93-0674-459e-acdc-97c0f2636148" />

#### Raw Data (CSV) → Amazon S3 (Staging) → AWS Glue ETL(PySpark) → S3 Data Warehouse (Parquet) → Glue Data Catalog → Amazon Athena (SQL Analytics)
This project demonstrates a complete cloud-based data pipeline built using AWS services.

## Tech Stack
Python
PySpark
AWS Glue (Visual ETL)
Amazon S3
AWS IAM
AWS Glue Crawler
Amazon Athena
Spotify Dataset (Albums, Artists, Tracks)

## Datasets links:
## Kaggle data you can find here:
https://www.kaggle.com/datasets/tonygordonjr/spotify-dataset-2023
## Processed data you can find here:
https://drive.google.com/drive/folders/1PgZQDvw5GnvVQuhV7-MtxIZHnLsZA-Zs

## Dataset used:
  The project uses three datasets:
    artists.csv
    albums.csv
    tracks.csv
These files contain Spotify metadata including artist details, album information, and track attributes.

## Project Workflow
## 1. Identity and Access Management (IAM)
To follow AWS security best practices, an IAM user was created instead of using the root account.
### Permissions Assigned
#### The IAM user was granted full access policies for:
 Amazon S3
 AWS Glue
 Amazon Athena
 
#### Glue Service Role
A dedicated AWS Glue service role was created with:
    AmazonS3FullAccess
This allows the Glue ETL job to read and write data to S3 buckets.

## 2. Data Storage Layer – (Amazon S3
### Folder Structure
spotify-data-engineering-project
│
├── staging/
│   ├── albums.csv
│   ├── artists.csv
│   └── tracks.csv
│
└── data-warehouse/

### Purpose
#### staging/
 Stores the raw Spotify CSV files.
#### data-warehouse/
 Stores the processed data in Parquet format with Snappy compression for optimized analytics performance.
 
## 3. ETL Pipeline – AWS Glue (PySpark)
AWS Glue Visual ETL was used to build a transformation pipeline.

### ETL Steps
#### 1. Read datasets from S3 staging layer
#### 2. Load the following datasets:
Artists
Albums
Tracks
#### 3. Perform joins:
* Join Artists and Albums using:
     artist_id = id
* Join the result with Tracks using:
      track_id 

#### 4. Data Cleaning
 Remove redundant columns
 Drop duplicate IDs
 Select only relevant fields

#### 5. Output
The final dataset is written to:
 S3 → data-warehouse/
 
## Glue Diagram Overview:
![Glue2](https://github.com/user-attachments/assets/884cb6f7-0178-4662-8cb5-b001a2dfd8dd)
Make sure each block must be having green tick as you can also see in the above diagram that means your working is fine to go ahead.Incase of having no green check on anyblock check the file in S3 properly uploaded or your each block configuration is fine or isn't it.
#### Format:
 Parquet
 Snappy Compression
This significantly improves performance for analytical queries.

#### Glue Job Configuration
Glue Version: 4.0
Language: Python 3
Worker Type: G.1X

## 4. Metadata Cataloging – AWS Glue Crawler
To enable querying, the transformed dataset is registered in the AWS Glue Data Catalog.

#### Steps
1. Create a Glue Crawler
2. Configure the crawler to scan:
 S3 → data-warehouse/
3. Create a database:
   spotify
  <img width="875" height="234" alt="image" src="https://github.com/user-attachments/assets/4608ef8f-f4f6-41e8-9fc6-77ba22c9fdc0" />
4. Run the crawler
The crawler automatically:
 Detects schema
 Creates a table in the Data Catalog.
  <img width="1492" height="313" alt="image" src="https://github.com/user-attachments/assets/5188ba83-b0c3-4412-ab45-b58ab4dee62b" />
## Crawler runs successful it looks like it.
<img width="1459" height="362" alt="image" src="https://github.com/user-attachments/assets/a68cc040-e8df-4b90-afc9-0c7e3b9d593e" />

## 5. Data Analysis – (Amazon Athena)
Amazon Athena allows querying the processed data directly from S3 using SQL.

#### Setup
An S3 location was configured to store Athena query results.

#### Query examples:

![athenaOutput](https://github.com/user-attachments/assets/407f4495-b00a-4957-8fca-046240bea1e4)

![athenaOutput2](https://github.com/user-attachments/assets/85c9cf27-8982-4798-8860-3baef7a27507)














