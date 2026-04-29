# WCF Calculator — Azure PaaS Deployment

A SOAP-based calculator web service built with Windows Communication Foundation (WCF) and deployed to Microsoft Azure App Service. Built as part of the Cloud Computing Development module at Leeds Beckett University.

The project covers the full lifecycle of a cloud-hosted service: local development in Visual Studio, testing via IIS Express, deployment to Azure App Service (PaaS), and service monitoring through the Azure portal. A C# console client is included to demonstrate the complete client-server interaction over SOAP/HTTP.

## What it does

The WCF service exposes four arithmetic operations:

| Operation | Description |
|-----------|-------------|
| Add | Returns the sum of two numbers |
| Subtract | Returns the difference |
| Multiply | Returns the product |
| Divide | Returns the quotient |

The console client takes two numbers as input, calls all four operations against the hosted service, and prints the results.

## Projects

```
WcfServiceCalc/   — WCF service hosted on IIS / Azure App Service
WcfClientCalc/    — C# console client that consumes the service over SOAP
```

## Tech stack

- C# / .NET Framework 4.x
- Windows Communication Foundation (WCF)
- Microsoft Azure App Service (PaaS)
- Visual Studio 2022
- IIS Express (local testing)

## Running locally

**Service:**
1. Open `WcfServiceCalc/WcfServiceCalc.sln` in Visual Studio
2. Press F5 — IIS Express will host the service and open the test page
3. Note the local endpoint URL (e.g. `http://localhost:PORT/Service1.svc`)

**Client:**
1. Open `WcfClientCalc/WcfClientCalc.sln` in Visual Studio
2. If the service URL has changed, update the endpoint in `app.config` under `ServiceReference1`
3. Press F5, enter two numbers when prompted

## Cloud deployment

The service was deployed to Azure App Service using the Web Deploy publish workflow in Visual Studio:

1. Create an Azure App Service (Windows, .NET Framework runtime)
2. In Visual Studio, right-click the service project → Publish
3. Select Azure App Service as the target and follow the wizard
4. Once deployed, update `app.config` in the client project with the Azure URL
5. Rebuild the client and run

The service was monitored using Azure Application Insights and the built-in App Service metrics (CPU, memory, request rates). Autoscaling rules were also configured to scale out under load.

## Cloud context

This project was part of an assessment comparing IaaS, PaaS, and SaaS deployment models. Azure App Service (PaaS) was chosen over raw VM deployment (IaaS) for this use case — it removes the need to manage the underlying OS and IIS configuration, while still giving enough control over the runtime environment. The trade-off is less flexibility at the infrastructure level, which is acceptable for a stateless service like this one.

## Notes

WCF is a Windows-specific technology targeting the .NET Framework. The service is not compatible with .NET Core or .NET 5+. If portability or containerisation is a requirement, a migration to ASP.NET Core Web API (REST) or gRPC would be the right path.

## Module

Cloud Computing Development — Leeds Beckett University
