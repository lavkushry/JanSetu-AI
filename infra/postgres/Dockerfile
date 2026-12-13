FROM postgres:18@sha256:64c8b0d31e4ab6ea665e8426ea406a94bf52de3c05b3a4a8bf713704eefa9328
RUN apt-get update && apt-get install -y --no-install-recommends postgresql-18-postgis-3 && rm -rf /var/lib/apt/lists/*
COPY infra/postgres/init.sql /docker-entrypoint-initdb.d/10-vault.sql
