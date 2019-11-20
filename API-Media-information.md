The metadata group of API calls allows to obtain information about anything stored in the media database, being artists,
releases or recordings.
 
New entities can be created and existing ones can be changed provided that we have the proper
authorization (i.e. administrator or creator with access to the page).

> If we wanted to be pedantic, our API regarding metadata should resemble the one of MusicBrainz,
> but let's keep things simple and for example ignore release-groups.

## Obtaining artist information

```
GET /api/v1/artist/<id>[?releases=1]
```

### Parameters

| Name | Description | Default |
|------|-------------|---------|
| `releases` | If true, return also a summary of albums for this artists in the `releases`  field | `0` |

### Response

`200 OK` with an [`Artist`](API-Entity-Reference#Artist) object, or `404 Not Found` if it was not found.

> As a reference: [equivalent MusicBrainz API response](https://musicbrainz.org/ws/2/artist/4a4ee089-93b1-4470-af9a-6ff575d32704?fmt=json&inc=tags+release-groups)

## Obtaining release information

```
GET /api/v1/release/<id>[?recordings=1]
```

### Parameters

| Name | Description | Default |
|------|-------------|---------|
| `recordings` | If false, omits the summary of recordings for the release in the `media` field | `0` |

### Response

`200 OK` returning a [`Release`](API-Entity-Reference#Release) object, or `404 Not Found` if the release does not exist.

> As a reference: [equivalent MusicBrainz API response](https://musicbrainz.org/ws/2/release/0f217ccb-e7c1-374e-8654-be4d16c054ec?fmt=json&inc=recordings)

## Obtaining recording information

```
GET /api/v1/recording/<id>
```

### Response

`200 OK` with a [`Recording`](API-Entity-Reference#Recording) object, or `404 Not Found` if the it does not exist.
