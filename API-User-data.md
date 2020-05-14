The `/user` and related group of API calls allows to get info about a user, its library, feed and a home screen
tailored to its service usage.

Users are referenced by IDs in the request, **`me` stands as a shortcut for the current user**.
An user can obtain only information about itself and public information about another user.

## Get user information

Gets information for a user with a given ID (or `me`).

```
GET /api/v1/user/<id>[?detail=1&prefs=1]
```

### Parameters

| Name | Description |
|------|-------------|
|`detail`|Returns also a `stats` field to generate an user page|
|`prefs`|Returns also the user preferences in `prefs`, can only be used if the user is the logged in user or a super-user|

### Sample Response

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
- Privacy settings are still enforced when updating a private field like email: the next query for that information will
  still return `null`.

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

### Sample Response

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

Accessing the user library by the user id.

```
GET /api/v1/library/<id>
```

### Response

`200 OK` if the user have a library, or `404 Not Found` if it was not found. `400 Bad Request` if the id is not valid.

## Home screen data

**Endpoint:** `/home`

_To do_

> This feature will be implemented at a later time

## Activity feed

**Endpoint:** `/feed`

_To do_

> This feature will be implemented at a later time
