FROM python:3.12-slim

WORKDIR /app

# Copier requirements.txt en premier pour profiter du cache Docker
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copier le reste du code source
COPY . .

EXPOSE 5000

CMD ["flask", "run", "--host=0.0.0.0"]
