FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r /app/requirements.txt

COPY ontology /app/ontology
COPY data /app/data
COPY src /app/src
COPY queries /app/queries
COPY tests /app/tests

ENV PYTHONUNBUFFERED=1

CMD ["python", "-m", "unittest", "discover", "-s", "tests", "-v"]
