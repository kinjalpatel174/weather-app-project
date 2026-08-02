# 🌦️ Weather Data Explorer API

A Python FastAPI application that fetches historical weather data from
the Open-Meteo API, stores the raw JSON in cloud storage (Google Cloud
Storage or AWS S3), and provides weather summaries.

## Features

* Fetch historical weather data
* Store raw JSON in GCS or AWS S3
* Weather summary endpoint
* FastAPI REST API
* Input validation and error handling

## Tech Stack

* Python
* FastAPI
* Uvicorn
* Requests
* Google Cloud Storage / AWS S3

## Installation

``` bash
git clone https://github.com/yourusername/weather-api.git
cd weather-api
python -m venv venv
venv\\\\\\\\Scripts\\\\\\\\activate
pip install -r requirements.txt
uvicorn app:app --reload
```

Open: - http://127.0.0.1:8000/docs

## API

### POST /store-weather-data

``` json
{
  "latitude":23.0225,
  "longitude":72.5714,
  "start\\\\\\\_date":"2024-01-01",
  "end\\\\\\\_date":"2024-01-07"
}
```

Response:

``` json
{"bucket\\\\\\\_path":"gs://bucket/weather.json"}
```

### GET /weather-summary

Returns average temperatures and total precipitation.

## Deployment

* Google Cloud Run
* AWS Lambda
* AWS App Runner

## Author

Kinjal Patel GitHub: https://github.com/kinjalpatel174

