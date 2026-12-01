






# Stage one: Build stage
FROM python:3.8-slim as Build

WORKDIR /app

RUN apt-get update && apt-get install -y \
    gcc \
    python3-dev \
    libmariadb-dev \
    pkg-config

COPY . .

RUN pip install flask mysqlclient


# Stage two: production stage

FROM python:3.8-slim 

WORKDIR /app

RUN apt-get update && apt-get install -y libmariadb3 && rm -rf /var/lib/apt/lists/*

COPY --from=Build /usr/local/lib/python3.8/site-packages /usr/local/lib/python3.8/site-packages
COPY --from=Build /app /app

EXPOSE 5000

CMD ["python", "app.py"]

