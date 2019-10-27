This living document aims to define the interface between the Harmony web application and its backend. The specification is by no way fixed and can change to accomodate for additional requirements and implementation problems that may incur down the line.

The interface consists of a JSON based REST API to retrieve profile and media information and a WebSocket endpoint for the player itself.

- **[Authentication](#authentication)**
  - [Token usage](#token-usage)
  - [Failed logins](#failed-logins)

- **[User data](#user-data-operations)**
  - [`/user/<id>` — User information](#get-user-information)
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
GET /api/v1/auth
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

## Get user information

Gets information for a user with a given ID (or `me`).

```
GET /api/v1/user/<id>[?detail=1&prefs=1]
```

### Parameters

| Name | Description|
|------|------------|
|`detail`|Returns also a `stats` field to generate an user page|
|`prefs`|Returns also the user preferences in `prefs`, can only be used if the user is the logged in user or a super-user|

### Response

```
Status: 200 OK
```
```json
{
  "id": 1,
  "login": "SadSatan",
  "name": "Stan Smith",
  "location": null,
  "bio": "There once was...",
  "email": null,
  "avatar_url": "https://cdn.harmony.stream/userpics/wtf666af.png",
  "stats": {
    "tbd": null
  },
  "prefs": {
    "private": { "mail": true, "name": false, "location": true },
    "theme": "hell"
  }
}
```

Some fields (like email) can be null if both of these apply:
- I am querying information for another user;
- That user has decided to keep that information private in his preferences.

## Update user information

```
PATCH /api/v1/user/<id>
```

- An user can only update him/herself (i.e. `me`), admins may be able to edit every user;
- Privacy settings are still enforced when updating a private field like email: the next query for that information will still return `null`.

### Parameters

All fields in an user object can be updated, except for `id`, `avatar_url` and anything under `stats`.

#### Example

```json
{
  "name": "John Cena",
  "email": "jc@autistici.org",
  "location": "San Francisco",
  "prefs": { "private": { "location": false } }
}
```

### Response

The response is the same as for GET with `prefs=1` and `detail=0`.

```
Status: 200 OK
```
```
{
  "id": 1,
  "login": "SadSatan",
  "name": "John Cena",
  "location": "San Francisco",
  "bio": "There once was...",
  "email": null,
  "avatar_url": "https://cdn.harmony.stream/userpics/wtf666af.png",
  "prefs": {
    "private": { "mail": true, "name": false, "location": false },
    "theme": "hell"
  }
}
```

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

> This section is in a transient state and some details like variant selection and media chunking still need to be clarified.

The server is required to push-notify the web application about the state of running jobs like on-demand transcoding. Notifications can be implemented using SSE or WebSockets; the latter is full-duplex and we can use it to:

- Request access to stream variant URLs for a given recording by ID, a recording can have variants at different bitrates;
- Since not all variants can be available (not yet transcoded) at a given time, the server pushes to the client status updates about the running transcoding jobs of interest;
- The player can request EME keys to decrypt the streams selected for playback

## Protocol

A secure WebSocket endpoint is available at `wss://{API_PATH}/md`, interchanged messages are serialized JSON objects, a `_m` field present in all messages identify one of the types explained below.

> Like all the other service API calls, token **bearer authentication is required to access the socket**, the HTTP header can be passed during the WebSocket handshake.

### Client `fetch` message

A `fetch` message is sent by the client to obtain the multimedia URLs of the object to be played in a `media` message. For now only audio is supported but the `cat` category field can be used in the future to request different types of media.

```json
{
  "_m": "fetch",
  "ent": { "cat": "music", "id": "[RECORDING_OR_VIDEO_ID]" },
  "encode": true,
  "notify": true
}
```

The optional "encode" field, if set to true, will immediately start transcoding of any non-already available stream variant.

The optional "notify" field tells the server to send `media` delta messages if the progress of a variant being processed is updated or switches to ready.

### Server `media` message

This message is sent by the server in response to `fetch`, it contains a list of streams linked to the media ID (1 for audio but can be more for video) and bitrate variants.

```json
{
  "_m": "media",
  "ent": { "cat": "music", "id": "[RECORDING_OR_VIDEO_ID]" },
  "delta": false,
  "streams": [
    {
      "id": 1,
      "type": "audio",
      "variants": [
        { "rate": 64000, "status": "unavailable" },
        { "rate": 128000, "status": "ready", "url": "[VARIANT_URL]" },
        { "rate": 320000, "status": "pending", "progress": 0 }
      ]
    }
  ]
}
```

`"delta": true` messages are sent when the client requests them using `"notify": true` in a `fetch`: they only contain streams and variants that were updated since the last `media` message for the same entity. The server will stop sending messages when all variants being processed switch to the "ready" state.

### Client `getkey` message

This message is sent by the client to obtain a key to decode a stream variant using EME Clear Keys.

```json
{
  "_m": "getkey",
  "ent": { "cat": "music", "id": "[RECORDING_OR_VIDEO_ID]" },
  "stream": 1,
  "rate": 128000,
  "kid": "[B64_KEY_ID]",
  "req": "[REQ_ID]"
}
```

"req" is a random chosen number that will be used to identify the response.
Rate limiting for this resource should be considered.

### Server `key` message

Self explanatory, answers to `getkey` giving back the key.

```json
{
  "_m": "key",
  "req": "[REQ_ID]",
  "key": "[B64_KEY]"
}
```