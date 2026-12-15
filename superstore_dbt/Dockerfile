
FROM python:3.12-slim

WORKDIR /app

# Install Git required by dbt
RUN apt-get update && \
    apt-get install -y --no-install-recommends git && \
    rm -rf /var/lib/apt/lists/*

# Install dbt Core and PostgreSQL adapter
RUN pip install --no-cache-dir \
    dbt-core==1.12.5 \
    dbt-postgres==1.11.0

ENTRYPOINT ["dbt"]
