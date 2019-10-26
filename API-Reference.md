This living document aims to define the interface between the Harmony web application and its backend. The specification is by no way fixed and can change to accomodate for additional requirements and implementation problems that may incur down the line.

The interface consists of a JSON based REST API to retrieve profile and media information and a WebSocket endpoint for the player itself.

# Schema

All API access in production is to be over HTTPS, however cleartext HTTP can be used in development builds.
The endpoint may vary and should be a configurable option at build time of the frontend, a default value can be `http://localhost/api/v1/` during development.

All data is sent and received as JSON.

# Authentication

For now, the authentication flow consists of a single step to obtain an access token from user credentials.
The provided token is then to be saved locally by the web application and used in place of user credentials (which MUST not be stored) for further access to the API.

Here is an example for an authentication request and response:
```
GET /auth
Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l


HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache

{
  "access_token": "[JWT_ACCESS_TOKEN]",
  "token_type": "bearer",
  "expires_in": 3600
}
```

The access token is a _[JSON Web Token (RFC 7519)](https://tools.ietf.org/html/rfc7519)_ encoded with the `HS256` algorithm (HMAC+SHA256), its secret is a random string private to the server while the payload looks like this:

```json
{
  "sub": "507f1f77bcf86cd799439011",
  "exp": 1572105000
}
```
- `sub` identifies the subject of the token and can be directly mapped to a MongoDB `ObjectId()` in the users collection;
- `exp` indicates when the token shall expire and matches the `expires_in` authentication response, it is expressed in UNIX time.

The server can easily decode a token using e.g. `PyJWT` and operate depending on its payload without having to manage an issued tokens data structure.

## Testing

With cURL: `curl -u "username:password" http://localhost/api/v1/auth`

## Failed login

A failed login attempt should return a `401 Unauthorized` response:

```
curl -i http://localhost/api/v1/auth -u foo:bar
HTTP/1.1 401 Unauthorized
{
  "message": "Bad credentials"
}
```