# E-Commerce.Web

The starting skeleton of an e-commerce backend in ASP.NET Core (C#). It is an early-stage project: the solution structure is in place, the features are not built yet.

## What is in the repo

- A layered solution: `Core/Domain`, `Core/Services`, `Core/ServicesAbstractions`, `Infrastructure/Presistance`, `Infrastructure/Presentation`, `Shared`, and the web host `E-Commerce.Web`.
- The web host sets up controllers and Swagger UI (development only), HTTPS redirection and controller routing in `Program.cs`.
- `Controllers/ProductsController.cs` holds a commented-out sketch of a products API (get by id, get all, add, update, delete) with a placeholder `Product` class. It is not active.
- The default `WeatherForecast` sample controller from the project template.

## Not implemented yet

Domain entities, database access, authentication, product catalog and orders are not in this repo.

## Run it

Needs the .NET SDK.

```bash
cd E-Commerce.Web
dotnet run
```

In development, Swagger UI is served by the app.

## Related

A more complete e-commerce backend and Angular frontend were built as the final project of the Route full-stack diploma (see the author's CV). It is not in this repo.
