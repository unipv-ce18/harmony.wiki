The `/search` endpoint allows to make any kind of search over the Harmony database.
Results are a distilled version of their representing objects, to get full data about an object, more specific API
calls need to be performed passing in its ID.

## Perform a search

```
GET /api/v1/search[?q=query&t=type&s=start&c=count]
```

### Parameters

| Name | Description | Default |
|------|-------------|---------|
| `q` | The query composed only of alphanumeric characters, spaces are replaced by the `+` character | **Required** |
| `t` | Type of result, one of `any`, `user`, `artist`, `release`, `recording` | `any` |
| `c` | Maximum number of object to return per category | `50` |
| `s` | Offset from start of results | `0` |

### Sample Response

```
Status: 200 OK
```
```json
{
  "artists": [
    {
      "id": "5dcee80e3389de729204f16f",
      "name": "A Dying Artist",
      "image": "https://s3.amazonaws.com/hyimg/artists/5dcee80e3389de729204f16f.jpg"
    }
  ],
  "releases": [
    {
      "id": "5dcef9eb36683f23960677ea",
      "name": "The Bones of a Dying World",
      "artist": "If These Trees Could Talk",
      "cover": "https://s3.amazonaws.com/hyimg/releases/5dcef9eb36683f23960677ea.jpg"
    },
    {
      "id": "5dce1fef232665671025b7bf",
      "name": "Embers of a Dying World",
      "artist": "Mors Principium Est",
      "cover": "https://s3.amazonaws.com/hyimg/releases/5dce1fef232665671025b7bf.jpg"
    }
  ],
  "recordings": [
    {
      "id": "5dcee67d05f97eac93f11ffa",
      "name": "Dying to Heal",
      "artist": "Architects", 
      "album": "Holy Hell"
    },
    {
      "id": "5dce7ebfbdf3fd97d22c48a0",
      "name": "Dying in the Sun",
      "artist": "The Cranberries", 
      "album": "Bury the Hatchet"
    },
    {
      "id": "5dceb55cb6db6e18afe8d5af",
      "name": "The Dying Flame of Existence",
      "artist": "Naglfar", 
      "album": "Téras"
    },
    {
      "id": "5dce7e1eebf7bb956efbd03f",
      "name": "Dying Light",
      "artist": "The Truth is Out There", 
      "album": "Lighthouses"
    },
    {
      "id": "5dced33c16cb526d6b39628c",
      "name": "Undying Love",
      "artist": "Two Steps from Hell", 
      "album": "Invincible"
    }
  ],
  "users":  [
    {
      "id": "5dce8d5c8284507dc80a792b",
      "nickname": "DyingJohn",
      "avatar_url": "https://s3.amazonaws.com/hyimg/users/5dce8d5c8284507dc80a792b.jpg"
    }
  ]
}
```

What can change:
- As this is for displaying search results we don't actually send the IDs of related entities (e.g. artists for songs);
- The result sorting order is still not defined and will be a mix of relevance and popularity.
