FROM postgres:15-alpine

# Default credentials (override with env when running container)
ENV POSTGRES_DB=appdb
ENV POSTGRES_USER=postgres
ENV POSTGRES_PASSWORD=postgres

# Copy initialization SQL scripts (will be run on first startup)
# NOTE: build context must include repository root so this path exists.
COPY updated-backend/supabase_sql/ /docker-entrypoint-initdb.d/

EXPOSE 5432
