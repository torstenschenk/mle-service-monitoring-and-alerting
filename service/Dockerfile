FROM python:3.10-slim-buster

RUN mkdir /app
COPY main.py requirements.txt model.bin /app/

WORKDIR /app

EXPOSE 8080

RUN pip install --upgrade pip && pip install -r requirements.txt
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
