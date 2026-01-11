# Imagen base con Python 3.11
FROM python:3.11-slim

# Evita que Python genere archivos .pyc y permite que los logs salgan en tiempo real
ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

WORKDIR /app

# Dependencias de sistema para MySQL, SpaCy y Playwright
RUN apt-get update && apt-get install -y \
    gcc \
    default-libmysqlclient-dev \
    pkg-config \
    libnss3 \
    libnspr4 \
    libgbm1 \
    libasound2 \
    && rm -rf /var/lib/apt/lists/*

# Instalar librerías de Python
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Descargar modelo de lenguaje para NLP
RUN python -m spacy download en_core_web_sm

# Instalar solo el navegador Chromium para el scraper
RUN playwright install chromium

COPY . .

# Exponemos el puerto de FastAPI
EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]