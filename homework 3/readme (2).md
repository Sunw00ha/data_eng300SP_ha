# DATA_ENG 300 Homework 3: NYC Taxi Analytics with PySpark

## Overview

This homework analyzes January 2026 NYC TLC yellow and green taxi trip data using PySpark on an AWS EC2 instance. The notebook cleans and standardizes the data, answers analytics questions, trains a fare prediction model, and uploads result outputs to S3.

## Dataset
Dataset month: January 2026

Input files:
- `yellow_tripdata_2026-01.parquet`
- `green_tripdata_2026-01.parquet`

Class S3 bucket:
s3://de300-hw3-nyctlc-549787090008-us-east-1-an/

## Environment
The assignment was completed on an EC2 instance in us-east-1 using a PySpark virtual environment called pyspark-venv.

## How to Run
SSH into the EC2 instance with port forwarding (something like this):
ssh -i "irene_ha_de300_key.pem" -L 8888:localhost:8888 ec2-user@ec2-34-239-122-1.compute-1.amazonaws.com

## Activate the PySpark virtual environment:
source pyspark-venv/bin/activate

## Go into the working directory:
cd irene-image/

## Start Jupyter Notebook:
jupyter notebook --ip=0.0.0.0 --no-browser

## Copy the taxi data from S3 into the local data/ folder:
mkdir -p data
aws s3 cp "s3://de300-hw3-nyctlc-549787090008-us-east-1-an/yellow_tripdata_2026-01.parquet" data/ --region us-east-1
aws s3 cp "s3://de300-hw3-nyctlc-549787090008-us-east-1-an/green_tripdata_2026-01.parquet" data/ --region us-east-1

## Open and run:
homework3.ipynb

## Outputs
Result tables and the predicted vs. actual fare plot were uploaded to: s3://ha-irene-lab03/nyc-taxi-assignment/

## Result table paths:
s3://ha-irene-lab03/nyc-taxi-assignment/trips_by_type/
s3://ha-irene-lab03/nyc-taxi-assignment/avg_fare_by_type/
s3://ha-irene-lab03/nyc-taxi-assignment/avg_distance_by_type/
s3://ha-irene-lab03/nyc-taxi-assignment/pickups_by_hour/

## Plot path:
s3://ha-irene-lab03/nyc-taxi-assignment/predicted_vs_actual_fare.png