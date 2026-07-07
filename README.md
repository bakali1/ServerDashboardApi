# API Registry Service

## Overview

The **API Registry Service** is a central API that provides information about all APIs running on the same server.

It acts as a discovery and monitoring service, allowing clients to retrieve details about available APIs, including their current status and basic metadata.

## Features

- List all registered APIs
- Retrieve the name of each API
- Check the current status of each API (Online/Offline)
- Centralized API discovery
- Simple REST interface

## Example Response

```json
[
  {
    "name": "User API",
    "status": "ONLINE",
    "url": "/api/users"
  },
  {
    "name": "Product API",
    "status": "ONLINE",
    "url": "/api/products"
  },
  {
    "name": "Order API",
    "status": "OFFLINE",
    "url": "/api/orders"
  }
]
```

## Use Cases

- Service discovery
- API monitoring
- Health dashboards
- Gateway integration
- Microservice environments

## Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/apis` | Returns all registered APIs and their status. |

## Response Fields

| Field | Description |
|-------|-------------|
| `name` | Name of the API |
| `status` | Current state of the API (`ONLINE` or `OFFLINE`) |
| `url` | Base URL or endpoint of the API |

## Technologies

- REST API
- JSON
- HTTP

## License

This project is available under the MIT License.