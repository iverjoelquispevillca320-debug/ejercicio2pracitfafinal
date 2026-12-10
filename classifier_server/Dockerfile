FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir --timeout=300 --retries=10 \
    --extra-index-url https://download.pytorch.org/whl/cpu \
    torch \
    && pip install --no-cache-dir --timeout=300 --retries=10 -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "classifier_api.py"]
