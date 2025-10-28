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
