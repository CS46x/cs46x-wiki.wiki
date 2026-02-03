_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# API Spec

## Purpose
Define endpoints/contracts and provide example requests/responses.

## Base URL(s)
- Dev: https://localhost:5000
- Prod: https://platform.arenaraid.com

## Authentication
Generates a JWT used to authenticate and authorize access.

`POST /api/oauth/token`

#### Login Payload
```
{
    "username":"your_username",
    "password":"your_password"}
```

#### Successful Login
```
{
    "expires_In": "2026-02-10T18:26:42.576406Z",
    "token_Type": "bearer",
    "access_Token": "valid_access_token"
}
```

## Endpoints
### `GET /tbd`
- Purpose: TBD
- Response: TBD

### `POST /tbd`
- Purpose: TBD
- Request: TBD
- Response: TBD
