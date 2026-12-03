# MSSQL on Linux with docker

```bash
cd && mkdir mssql && cd mssql
echo "MSSQL_SA_PASSWORD='waozuJeus1On'
MSSQL_PID=EnterpriseDeveloper" > .env
chmod 600 .env
vim .env

vim docker-compose.yml
services:
  mssql:
    image: mcr.microsoft.com/mssql/server:2025-latest
    container_name: mssql
    hostname: mssql
    restart: unless-stopped
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_SA_PASSWORD: "${MSSQL_SA_PASSWORD}"
      # EnterpriseDeveloper | StandardDeveloper | Express | Standard | Enterprise | <Produktkey>
      MSSQL_PID: "${MSSQL_PID:-EnterpriseDeveloper}"
      # Collation greift nur beim ersten Start (leeres Volume)
      MSSQL_COLLATION: "Latin1_General_CI_AS"
      # RAM-Limit fuer SQL Server in MB, kleiner als mem_limit waehlen
      MSSQL_MEMORY_LIMIT_MB: "3072"
      MSSQL_AGENT_ENABLED: "true"
      TZ: "Europe/Berlin"
    ports:
      - "127.0.0.1:1433:1433"
    volumes:
      - mssql-data:/var/opt/mssql
    mem_limit: 4g
    stop_grace_period: 60s
    healthcheck:
      test: ["CMD-SHELL", "SQLCMDPASSWORD=\"$$MSSQL_SA_PASSWORD\" /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C -b -Q 'SELECT 1' || exit 1"]
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 30s

volumes:
  mssql-data:


docker compose up -d
docker compose ps


# Connection Test:
docker exec -it mssql /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C -Q "SELECT @@VERSION"
```
