````markdown
# API Reference

This page documents the HTTP API endpoints. Add full request/response examples and authentication details.

## Authentication

- Method: Bearer token / API key / OAuth
- Header: `Authorization: Bearer <token>`

## Example Endpoints

- `GET /api/v1/health` — service health
- `POST /api/v1/auth/login` — authenticate user
- `GET /api/v1/users` — list users
- `GET /api/v1/users/{id}` — get user details

### Example: Login

Request:

```http
POST /api/v1/auth/login HTTP/1.1
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```
````

Response:

```http
HTTP/1.1 200 OK
{
  "token": "eyJhb...",
  "user": { "id": "...", "email": "user@example.com" }
}
```

Extend each endpoint with parameters, sample errors, and status codes.

```

```
