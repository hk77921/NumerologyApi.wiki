# Deployment Guide for Numerology API

This guide provides instructions for deploying the Numerology API in different environments.

## Local Development

### Prerequisites
- .NET 6.0 SDK or later
- Visual Studio 2022, VS Code, or any preferred IDE

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/hk77921/NumerologyApi.git
   cd NumerologyApi
   ```

2. **Restore dependencies**
   ```bash
   dotnet restore
   ```

3. **Build the project**
   ```bash
   dotnet build
   ```

4. **Run the application**
   ```bash
   dotnet run
   ```

5. **Access the API**
   - API will be available at: `http://localhost:5000/api/numerology`
   - Swagger UI will be available at: `http://localhost:5000/swagger`

## Docker Deployment

### Prerequisites
- Docker installed on your system

### Steps

1. **Create a Dockerfile in the project root**
   ```dockerfile
   FROM mcr.microsoft.com/dotnet/aspnet:6.0 AS base
   WORKDIR /app
   EXPOSE 80

   FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build
   WORKDIR /src
   COPY ["NumerologyApi.csproj", "."]
   RUN dotnet restore "NumerologyApi.csproj"
   COPY . .
   RUN dotnet build "NumerologyApi.csproj" -c Release -o /app/build

   FROM build AS publish
   RUN dotnet publish "NumerologyApi.csproj" -c Release -o /app/publish

   FROM base AS final
   WORKDIR /app
   COPY --from=publish /app/publish .
   ENTRYPOINT ["dotnet", "NumerologyApi.dll"]
   ```

2. **Build the Docker image**
   ```bash
   docker build -t numerology-api .
   ```

3. **Run the Docker container**
   ```bash
   docker run -d -p 8080:80 --name numerology-api-container numerology-api
   ```

4. **Access the API**
   - API will be available at: `http://localhost:8080/api/numerology`
   - Swagger UI will be available at: `http://localhost:8080/swagger`

## Azure App Service Deployment

### Prerequisites
- Azure account
- Azure CLI installed

### Steps

1. **Create a publish profile in Visual Studio**
   - Right-click on the project in Solution Explorer
   - Select "Publish"
   - Choose "Azure App Service" as the target
   - Follow the wizard to create a new App Service or select an existing one

2. **Or deploy using Azure CLI**
   ```bash
   # Login to Azure
   az login

   # Create a resource group
   az group create --name NumerologyApiGroup --location eastus

   # Create an App Service plan
   az appservice plan create --name NumerologyApiPlan --resource-group NumerologyApiGroup --sku B1

   # Create a web app
   az webapp create --resource-group NumerologyApiGroup --plan NumerologyApiPlan --name numerology-api

   # Configure the web app to use .NET 6.0
   az webapp config set --resource-group NumerologyApiGroup --name numerology-api --net-framework-version v6.0

   # Deploy the application
   dotnet publish -c Release
   cd bin/Release/net6.0/publish
   zip -r site.zip *
   az webapp deployment source config-zip --resource-group NumerologyApiGroup --name numerology-api --src site.zip
   ```

3. **Configure CORS for your frontend (if needed)**
   ```bash
   az webapp cors add --resource-group NumerologyApiGroup --name numerology-api --allowed-origins https://your-frontend-domain.com
   ```

## AWS Elastic Beanstalk Deployment

### Prerequisites
- AWS account
- AWS CLI installed and configured
- EB CLI installed

### Steps

1. **Initialize Elastic Beanstalk**
   ```bash
   eb init
   ```

2. **Create the application**
   ```bash
   # Create a new environment
   eb create numerology-api-env

   # Deploy the application
   eb deploy
   ```

3. **Configure environment variables (if needed)**
   ```bash
   eb setenv ASPNETCORE_ENVIRONMENT=Production
   ```

## Environment-Specific Configuration

Update the `appsettings.json` file to include environment-specific settings:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=numerology;User=sa;Password=yourPassword;"
  },
  "Cors": {
    "AllowedOrigins": [
      "http://localhost:5173",
      "https://your-production-frontend.com"
    ]
  },
  "ApiSettings": {
    "EnableSwagger": true
  }
}
```

For production, create an `appsettings.Production.json` file:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Error",
      "Microsoft.AspNetCore": "Error"
    }
  },
  "ApiSettings": {
    "EnableSwagger": false
  }
}
```

## Security Considerations

1. **Enable HTTPS**
   - Uncomment `app.UseHttpsRedirection()` in `Program.cs`
   - Configure SSL certificates in production environments

2. **Implement API Key Authentication**
   - Add API key validation middleware to secure the API endpoints

3. **Rate Limiting**
   - Consider adding rate limiting to prevent abuse of the API:

   ```csharp
   builder.Services.AddRateLimiter(options =>
   {
       options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(httpContext =>
           RateLimitPartition.GetFixedWindowLimiter(
               partitionKey: httpContext.Connection.RemoteIpAddress?.ToString() ?? httpContext.Request.Headers.Host.ToString(),
               factory: partition => new FixedWindowRateLimiterOptions
               {
                   AutoReplenishment = true,
                   PermitLimit = 100,
                   QueueLimit = 0,
                   Window = TimeSpan.FromMinutes(1)
               }));
   });
   ```

## Health Checks

Add health check endpoints to monitor your API:

```csharp
// In Program.cs
builder.Services.AddHealthChecks();

// In app configuration
app.MapHealthChecks("/health");
```

## Monitoring

1. **Application Insights for Azure**
   ```csharp
   // In Program.cs
   builder.Services.AddApplicationInsightsTelemetry();
   ```

2. **CloudWatch for AWS**
   - Configure AWS CloudWatch for monitoring and logging

## CI/CD Pipeline

### GitHub Actions Example

Create `.github/workflows/deploy.yml`:

```yaml
name: Build and Deploy

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: 6.0.x
    - name: Restore dependencies
      run: dotnet restore
    - name: Build
      run: dotnet build --no-restore
    - name: Test
      run: dotnet test --no-build --verbosity normal

  deploy:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: 6.0.x
    - name: Publish
      run: dotnet publish -c Release -o publish
    - name: Deploy to Azure
      uses: azure/webapps-deploy@v2
      with:
        app-name: 'numerology-api'
        publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
        package: './publish'
```

## Troubleshooting

### Common Issues

1. **CORS Errors**
   - Ensure the CORS policy in `Program.cs` includes all necessary origins
   - Check that frontend requests include proper headers

2. **Database Connection Issues**
   - Verify connection strings in your environment configuration
   - Check firewall settings for database access

3. **Deployment Failures**
   - Check application logs for detailed error messages
   - Verify that the deployment environment has the correct .NET version

4. **Performance Issues**
   - Add caching for frequently used calculations
   - Consider scaling the service horizontally in production

### Logging

Configure structured logging to help with debugging:

```csharp
// In Program.cs
builder.Host.UseSerilog((ctx, lc) => lc
    .WriteTo.Console()
    .WriteTo.File("logs/numerology-api-.log", rollingInterval: RollingInterval.Day));
```