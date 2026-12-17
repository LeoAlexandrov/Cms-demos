FROM mcr.microsoft.com/dotnet/aspnet:11.0 AS base
EXPOSE 8080
COPY publish/ app/
WORKDIR /app
ENTRYPOINT ["dotnet", "DemoSite.dll"]
