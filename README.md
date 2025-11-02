# Hands-On Deploy on Azure 🚀

ASP.NET Core Web API project with Docker containerization and automated deployment to Azure Web App using Azure DevOps CI/CD pipeline.

## 🏗️ Project Structure

```
hands-on-deploy-on-azure/
├── 📁 Properties/
│   └── launchSettings.json      # Development launch settings
├── 📁 bin/                      # Build output (ignored in git)
├── 📁 obj/                      # Build temp files (ignored in git)
├── 📄 Program.cs                # Main application entry point
├── 📄 hands-on-deploy-on-azure.csproj  # Project configuration
├── 📄 appsettings.json          # Application configuration
├── 📄 appsettings.Development.json     # Development-specific settings
├── 📄 hands-on-deploy-on-azure.http    # HTTP test requests
├── 🐳 Dockerfile               # Docker container configuration
├── 🐳 docker-compose.yml       # Docker Compose orchestration
├── 📄 .dockerignore            # Docker ignore patterns
├── 📄 .gitignore               # Git ignore patterns
└── 📄 README.md                # This file
```

## ✨ Features

- **ASP.NET Core 9.0** - Latest .NET Web API framework
- **Docker Support** - Full containerization with multi-stage builds
- **OpenAPI/Swagger** - Interactive API documentation
- **Azure DevOps Integration** - Automated CI/CD pipeline
- **Resource Group Management** - Organized Azure resource deployment
- **WeatherForecast API** - Sample RESTful endpoint

## 🚀 Azure DevOps & Deployment

### 🔄 Automated CI/CD Pipelines
This project is configured with **Azure DevOps** for continuous integration and deployment:

- **Source Control**: Git repository integrated with Azure DevOps
- **Build Pipeline**: Automatic builds on code changes
- **Release Pipeline**: Automated deployment to Azure Web App
- **Resource Group**: Dedicated Azure resource group for this project
- **Web App Service**: Hosted on Azure App Service with Docker container support

### 🎯 Deployment Flow
1. **Code Push** → Azure DevOps detects changes
2. **Build Stage** → Creates Docker image and artifacts
3. **Release Stage** → Deploys to Azure Web App automatically
4. **Live Application** → Available on Azure Web App URL

## 🛠️ Getting Started

### Prerequisites
- **.NET 9.0 SDK** - For local development
- **Docker Desktop** - For containerization
- **Azure CLI** - For Azure management (optional)
- **Git** - For version control

### 🏃‍♂️ Local Development

```bash
# Clone and navigate to project
git clone <repository-url>
cd hands-on-deploy-on-azure

# Restore dependencies
dotnet restore

# Run locally with .NET
dotnet run --urls "http://localhost:5050"

# Or run with Docker Compose
docker-compose up --build
```

### 📡 API Endpoints

| Method | Endpoint | Description | Response |
|--------|----------|-------------|----------|
| `GET` | `/weatherforecast` | Get weather forecast data | JSON array of weather data |
| `GET` | `/swagger` | Interactive API documentation | Swagger UI |

**Local URLs:**
- **API**: http://localhost:5050/weatherforecast
- **Swagger**: http://localhost:5050/swagger

## 🔐 Azure Deployment Configuration

### � Credentials Management
For security reasons, Azure deployment credentials are not stored in this repository. 

**Configure your deployment credentials:**
1. Set up Azure DevOps service connections
2. Configure deployment credentials as secure variables in your pipeline
3. Use Azure Key Vault for production secrets
4. Never commit credentials to source control

**Required Environment Variables:**
- `AZURE_CLIENT_ID` - Azure service principal client ID
- `AZURE_CLIENT_SECRET` - Azure service principal secret
- `AZURE_TENANT_ID` - Azure tenant ID
- `AZURE_SUBSCRIPTION_ID` - Target Azure subscription

## 🔨 Build and Test

```bash
# Build the project
dotnet build

# Run tests (if any)
dotnet test

# Build Docker image locally
docker build -t hands-on-deploy-on-azure .

# Run Docker container
docker run -p 5050:8080 hands-on-deploy-on-azure

# Test API endpoint
curl http://localhost:5050/weatherforecast
```

## 📦 Docker Commands

```bash
# Build and run with Docker Compose
docker-compose up --build

# Run in detached mode
docker-compose up -d

# Stop services
docker-compose down

# View logs
docker-compose logs -f
```

## 🌐 Azure Resources

- **Resource Group**: Dedicated resource group in Azure
- **App Service Plan**: Linux-based hosting plan
- **Web App**: Container-based Azure Web App
- **Application Insights**: Monitoring and diagnostics (if configured)

## 📝 Notes

- Project uses **implicit usings** and **file-scoped namespaces**
- **RootNamespace** is set to `HandsOnDeployOnAzure`
- Configured for **Linux containers** in Azure
- **HTTPS redirection** enabled for production
- **Development/Production** environment configurations