# Build stage
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build

LABEL org.opencontainers.image.source="https://github.com/Dhyperfox/devops-lab"

WORKDIR /src

COPY . .

RUN dotnet restore TaskManager.Api.csproj

RUN dotnet publish TaskManager.Api.csproj -c Release -o /app/publish --no-restore

# Runtime stage

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime

WORKDIR /app

RUN sed -i 's|http://|https://|g' /etc/apt/sources.list.d/ubuntu.sources \
    && apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

RUN useradd --create-home --shell /bin/bash appuser

COPY --from=build /app/publish .

RUN chown -R appuser:appuser /app

USER appuser

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

ENTRYPOINT ["dotnet", "TaskManager.Api.dll"]
