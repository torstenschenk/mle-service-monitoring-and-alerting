# Create the API

Before we can **monitor our application**, we need to create an **API** for it.

## Create the API

We will create a small **API** using **fastAPI** that loads a **trained model** and **predicts** if a sentence is **spam** or not. You will find the code in the file `main.py` in the service directory.

```python
# importing the needed libraries
import pickle
import re
from fastapi import FastAPI
import uvicorn

# creating the app
app = FastAPI()

# loading the model
with open('model.bin', 'rb') as f_in:
    model = pickle.load(f_in)

# using the same preprocessor function for the new data as for the train data
def preprocessor(text):
    text = re.sub('<[^>]*>', '', text) # Effectively removes HTML markup tags
    emoticons = re.findall('(?::|;|=)(?:-)?(?:\)|\(|D|P)', text)
    text = re.sub('[\W]+', ' ', text.lower()) + ' '.join(emoticons).replace('-', '')
    return text

# function for the classification
def classify_message(model, message):
    message = preprocessor(message)
    label = model.predict([message])[0]
    spam_prob = model.predict_proba([message])
    return {'label': label, 'spam_probability': spam_prob[0][1]}

# Writing a function for the landing page with a fastapi decorator
@app.get('/')
def get_root():
	return {'message': 'Welcome to the spam detection API'}

# Writing a function for the prediction with a fastapi decorator that fetches the message
@app.get('/spam_detection_path/{message}')
async def detect_spam_path(message: str):
	return classify_message(model, message)

# run the app
if __name__ == '__main__':
    uvicorn.run(app)
```

But because we want to **monitor the API** with **Prometheus**, we need to add a few lines of code.

```python
from prometheus_fastapi_instrumentator import Instrumentator

# creating the app
app = FastAPI()

# The Instrumentator class provides a simple way to instrument FastAPI applications for Prometheus monitoring.
# By calling the instrument() method, it hooks into the FastAPI app to collect metrics on incoming requests,
# response times, and other relevant data. The expose() method then sets up an endpoint (typically /metrics) 
# where these metrics can be accessed by Prometheus.
Instrumentator().instrument(app).expose(app)
```

The rest of the code stays the same. **Prometheus** is a **monitoring tool** that collects **metrics** from monitored targets by **scraping metrics HTTP endpoints** on these targets. The **Prometheus FastAPI Instrumentator** automatically **exposes metrics** about the FastAPI application it is attached to.

## Create the Dockerfile

Now we need to create a **Dockerfile** to **containerize our API**. You will find the Dockerfile in the service directory.

```dockerfile
# Use official Python runtime as a parent image
FROM python:3.11.13-slim-bookworm

# Set working directory
WORKDIR /app
# Copy application files
COPY main.py requirements.txt model.bin /app/
# Expose the port the app runs on
EXPOSE 8080
# Install dependencies
RUN pip install --upgrade pip 
RUN pip install -r requirements.txt

# Command to run the application
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
```

## Create the requirements.txt

We also need to create a **requirements.txt file** to install the **needed libraries**. You will find the requirements.txt file in the service directory.
