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

### Sample Response

```
Status: 200 OK
```
```json
{
  "id": "5dcefa3d6518ad9d8eaa1415",
  "name": "The Prodigy",
  "sort_name": "Prodigy, The",
  "country": "GB",
  "life_span": {"begin": "1990", "end":  null},
  "tags": [
    {"name": "electronic", "weight": 10},
    {"name": "industrial", "weight": 2},
    {"name": "british", "weight": 1}
  ],
  "releases": [
    {
      "id": "5dce8fe34a6c4dd31ba901f7",
      "name": "The Fat of the Land",
      "date": "1997-06-30",
      "type": "album",
      "cover": "https://s3.amazonaws.com/hyimg/albumart/5dce8fe34a6c4dd31ba901f7.jpg"
    }
  ]
}
```

> As a reference: [equivalent MusicBrainz API response](https://musicbrainz.org/ws/2/artist/4a4ee089-93b1-4470-af9a-6ff575d32704?fmt=json&inc=tags+release-groups)

## Obtaining release information

```
GET /api/v1/release/<id>[?recordings=1]
```

### Parameters

| Name | Description | Default |
|------|-------------|---------|
| `recordings` | If true, return also a summary of recordings for the album in the `media`  field | `0` |

### Sample Response

```
Status: 200 OK
```
```json
{
  "id": "5dce8fe34a6c4dd31ba901f7",
  "name": "The Fat of the Land",
  "date": "1997-06-30",
  "artist": {
    "id": "5dcefa3d6518ad9d8eaa1415",
    "name": "The Prodigy"
  },
  "type": "album",
  "cover": "https://s3.amazonaws.com/hyimg/albumart/5dce8fe34a6c4dd31ba901f7.jpg",
  "media": [
    {
      "title": null,
      "tracks": [
        {
          "id": "5dce8fe34a6c4dd31ba901f8",
          "title": "Smack My Bitch Up",
          "length": 342733
        },
        {
          "id": "5dce8fe34a6c4dd31ba901f8",
          "title": "Breathe",
          "length": 334800
        }
      ]
    }
  ]
}
```

> As a reference: [equivalent MusicBrainz API response](https://musicbrainz.org/ws/2/release/0f217ccb-e7c1-374e-8654-be4d16c054ec?fmt=json&inc=recordings)

## Obtaining recording information

```
GET /api/v1/recording/<id>
```

### Sample Response

```
Status: 200 OK
```
```json
{
  "id": "5dce8fe34a6c4dd31ba901f8",
  "title": "Breathe",
  "length": 334800,
  "artist": {
    "id": "5dcefa3d6518ad9d8eaa1415",
    "name": "The Prodigy"
  },
  "release": {
    "id": "5dce8fe34a6c4dd31ba901f7",
    "name": "The Fat of the Land",
    "date": "1997-06-30",
    "type": "album",
    "cover": "https://s3.amazonaws.com/hyimg/albumart/5dce8fe34a6c4dd31ba901f7.jpg"
  }
}
```
