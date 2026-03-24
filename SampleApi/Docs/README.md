# Sample .NET Web API

This is a sample **ASP.NET Core .NET 8 minimal API** project with:
- Product APIs
- Order APIs
- A Markdown documentation file
- An OpenAPI specification file

## Project structure

```text
sample-dotnet-webapp/
├── README.md
├── openapi.yaml
└── SampleApi/
    ├── Program.cs
    └── SampleApi.csproj
```

## APIs included

### Products
- `GET /api/products`
- `GET /api/products/{id}`
- `POST /api/products`
- `PUT /api/products/{id}`
- `DELETE /api/products/{id}`

### Orders
- `GET /api/orders`
- `GET /api/orders/{id}`
- `POST /api/orders`

## Run locally

```bash
cd SampleApi
dotnet restore
dotnet run
```

Default local URL is usually similar to:

```text
http://localhost:5000
https://localhost:5001
```

## Example request

```bash
curl http://localhost:5000/api/products
```

## Notes
- Data is stored in memory for simplicity.
- The `openapi.yaml` file documents the sample endpoints.
- You can extend this project with controllers, a database, authentication, and Swagger UI.
