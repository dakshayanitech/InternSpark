
# Iris Classification API using FastAPI and Docker

## Project Overview

This project demonstrates how to train a Machine Learning model using the Iris dataset, expose it through a FastAPI REST API, and containerize the application using Docker.

The model predicts the Iris flower species based on four input features:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

## Technologies Used

* Python
* Scikit-Learn
* FastAPI
* Uvicorn
* Docker
* Google Colab

## Dataset

The project uses the Iris dataset available in Scikit-Learn.

Classes:

* Setosa
* Versicolor
* Virginica

## Model Training

The model was trained using a Random Forest Classifier.

Training steps:

1. Load Iris dataset
2. Split dataset into training and testing sets
3. Train Random Forest model
4. Evaluate accuracy
5. Save model as `model.pkl`

## Project Structure

Iris Project/

├── app.py

├── model.pkl

├── requirements.txt

├── Dockerfile

└── README.md

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Run Application Locally

```bash
uvicorn app:app --reload
```

Open:

http://127.0.0.1:8000/docs

## Build Docker Image

```bash
docker build -t iris-api .
```

## Run Docker Container

```bash
docker run -p 8000:8000 iris-api
```

Open:

http://127.0.0.1:8000/docs

## API Endpoint

### POST /predict

Sample Request

```json
{
  "sepal_length": 5.1,
  "sepal_width": 3.5,
  "petal_length": 1.4,
  "petal_width": 0.2
}
```

Sample Response

```json
{
  "prediction": "setosa"
}
```

## Results

* Model trained successfully
* FastAPI endpoint created
* Docker containerized application
* Prediction endpoint tested successfully

## Author

Dakshayani

