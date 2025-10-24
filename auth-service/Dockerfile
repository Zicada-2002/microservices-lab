FROM python:3.11
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
RUN apt-get update && apt-get install -y postgresql-client
COPY . .
CMD ["sh", "-c", "gunicorn --version && exec gunicorn auth_service.wsgi:application --bind 0.0.0.0:8000"]
