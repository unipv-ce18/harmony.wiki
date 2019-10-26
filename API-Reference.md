This living document aims to define the interface between the Harmony web application and its backend. The specification is by no way fixed and can change to accomodate for additional requirements and implementation problems that may incur down the line.

The interface consists of a JSON based REST API to retrieve profile and media information and a WebSocket endpoint for the player itself.

- **[Authentication](#authentication)**
  - [Token usage](#token-usage)
  - [Failed logins](#failed-logins)

- **[User data](#user-data-operations)**
  - [`/user/<id>` — User information](#generic-user-information)
  - [`/user/<id>/library` — Library](#user-library)
  - [`/home` — Home screen](#home-screen-data)
  - [`/feed` — Activity feed](#activity-feed)

- **[Media metadata](#media-metadata-operations)**
  - [`/artist/<id>` — Artists](#artist-information)
  - [`/release/<id>` — Releases](#release-information)
  - [`/recording/<id>` — Recordings](#recording-information)

- **[Media Delivery WebSocket](#media-delivery-websocket)**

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

> Authentication can be tested using cURL: `curl -u "username:password" http://localhost/api/v1/auth`

### Token usage

All the other API calls require user authentication via the HTTP header `Authorization: Bearer [ACCESS_TOKEN]`.
Calls missing this header simply return `401 Unauthorized`.

### Failed logins

A failed login attempt should return a `401 Unauthorized` response:

```
curl -i http://localhost/api/v1/auth -u foo:bar
HTTP/1.1 401 Unauthorized
{
  "message": "Bad credentials"
}
```

# User data operations

The `/user` and related group of API calls allows to get info about a user, its library, feed and a home screen tailored to its service usage.

Users are referenced by IDs in the request, **`me` stands as a shortcut for the current user**.
An user can obtain only information about itself and public information about another user.

## Generic user information

**Endpoint:** `/user/<id>`

_To do_

## User library

**Endpoint:** `/user/<id>/library`

_To do_

## Home screen data

**Endpoint:** `/home`

_To do_

> This feature will be implemented at a later time

## Activity feed

**Endpoint:** `/feed`

_To do_

> This feature will be implemented at a later time

# Media metadata operations

The metadata group of API calls allows to obtain information about anything stored in the media database, being artists, releases or recordings.

> If we wanted to be pedantic, our API regarding metadata should resemble the one of MusicBrainz,
> but let's keep things simple and for example ignore release-groups.

## Artist information

**Endpoint:** `/artist/<id>`

_To do_

## Release information

**Endpoint:** `/release/<id>`

_To do_

## Recording information

**Endpoint:** `/recording/<id>`

_To do_

# Media Delivery WebSocket

_To do_