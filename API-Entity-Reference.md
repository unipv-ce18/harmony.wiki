In this page you can find a list of entity types that can be used inside the API.

Classifying resources this way allows us to better organize our documentation and to lean towards a DRY approach in the
implementation of the API itself.

# Main entities

## `Artist`

Describes an artist in the Harmony database.

| Field | Description | Type |
|-------|-------------|------|
|`id`|The artist ID in the database|`dbid`|
|`name`|The name of the artist|`string`|
|`sort_name`|Name used for sorting (a list)|`string`|
|`country`|ISO 3166 code of the country of origin e.g. `US` or `DE`|`string`|
|`life_span.begin`|The start of activity, in `YYYY` or `YYYY-MM-DD` format|`string`|
|`life_span.end`|When the group disbanded or `null` if still active|`string`|
|`genres[]`|Array of genres for the artist, sorted by relevance|`string`|
|`bio`|Biography or information about the artist|`string`|
|`links`|Map of links to artist website or social pages|`string->url`|
|`members[].name`|Name of a group member|`string`|
|`members[].role`|Comma-separated list of roles for the member|`string`|
|`releases[]`|Array of the artist's releases|[`ReleaseRef`](#ReleaseRef)|

### Example

```json
{
  "id": "5dcefa3d6518ad9d8eaa1415",
  "name": "The Prodigy",
  "sort_name": "Prodigy, The",
  "country": "GB",
  "life_span": {"begin": "1990", "end":  null},
  "genres": ["electronic", "industrial", "british"],
  "bio": "The Prodigy are an English electronic dance music band from Braintree, Essex, formed in 1990 by keyboardist and songwriter Liam Howlett...",
  "links": {
    "website": "http://www.theprodigy.com/",
    "twitter": "https://twitter.com/the_prodigy",
    "instagram": "https://www.instagram.com/theprodigyofficial/"
  },
  "members": [
    {
      "name": "Keith Flint",
      "role": "dancing, lead vocals"
    },
    {
      "name": "Liam Howlett",
      "role": "keyboards, synthesizers"
    },
    {
      "name": "Maxim Reality",
      "role": "MC, beatboxing"
    }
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

## `Release`

Completely describes a release for an artist.

| Field | Description | Type |
|-------|-------------|------|
|`id`|The ID of the release in the database|`dbid`|
|`name`|The name of the release|`string`|
|`date`|The release date, can be in `YYYY` or `YYYY-MM-DD` format|`string`|
|`artist`|The album artist of this release|[`ArtistRef`](#ArtistRef)|
|`type`|One of `album`, `single`, `ep`, `compilation`, `live` or `remix`|`string`|
|`cover`|The location of the cover art for the album|`url`|
|`media[].title`|The title for a disc, can be `null`|`string`|
|`media[].tracks[]`|Array of tracks for the media (CD)|[`SongRef`](#SongRef)|

Related content:
- [MusicBrainz Release Group types](https://musicbrainz.org/doc/Release_Group/Type);
- [Example of 2xCD release with disc subtitles](https://musicbrainz.org/release/e5f21f8a-7bc9-4250-b26e-34431e73962c).

### Example

```json
{
  "id": "5dce9e43c408186633e2fcbf",
  "name": "SkyWorld",
  "date": "2012-10-25",
  "artist": {
    "id": "5dce1eb991e3da7326da028e",
    "name": "Two Steps from Hell"
  },
  "type": "album",
  "cover": "https://s3.amazonaws.com/hyimg/albumart/5dce9e43c408186633e2fcbf.jpg",
  "media": [
    {
      "title": null,
      "tracks": [
        {
          "id": "5dced1813f69d3eb64dbf983",
          "title": "All Is Hell That Ends Well",
          "length": 233000
        },
        {
          "id": "5dce8fe34a6c4dd31ba901f8",
          "title": "Titan Dream",
          "length": 243000
        },
        {
          "id": "5dce1e9456750fbb33157584",
          "title": "SkyWorld",
          "length": 192000
        },
        {
          "id": "5dce0a1ec2c029f3ff9adce4",
          "title": "El Dorado",
          "length": 254000
        }
      ]
    }
  ]
}
```

## `Song`

Describes a song in its entirety, that is a track inside a release. 

| Field | Description | Type |
|-------|-------------|------|
|`id`|The ID of this song inside the database|`dbid`|
|`title`|The name of the recording|`string`|
|`length`|The length of the track in milliseconds|`number`|
|`artist`|The album artist of this release|[`ArtistRef`](#ArtistRef)|
|`release`|The release this song is bound to|[`ReleaseRef`](#ReleaseRef)|

### Example

```json
{
  "id": "5dce9c23a7065f74abd6e85b",
  "title": "Brain Freeze",
  "length": 254000,
  "artist": {
    "id": "5dce9ace80e5098f1f8903bb",
    "name": "Frank Klepacki & The Tiberian Sons"
  },
  "release": {
    "id": "5dce6d0593c7a5450c44f01e",
    "name": "Live at MAGFest 2019",
    "date": "2019",
    "type": "live",
    "cover": "https://s3.amazonaws.com/hyimg/albumart/5dce6d0593c7a5450c44f01e.jpg"
  }
}
```

# References

References can be used in regular objects to link to related entities. They contain the ID of the interested entity
along with commonly used information to reduce the number of requests made to retrieve data.

> As usual, content of these objects may change to accommodate for future changes in the API.

### `ArtistRef`

An artist reference holds the ID and the name for the artist:

```json
{
  "id": "5dce5fe2a1907bc7de40b15c",
  "name": "Anaal Nathrakh"
}
```


### `ReleaseRef`

A release reference holds also date, type and cover art for display:

```json
{
  "id": "5dce64d391aba37dee0a1bcd",
  "name": "Age of the Fifth Sun",
  "date": "2010-05-17",
  "type": "album",
  "cover": "https://s3.amazonaws.com/hyimg/albumart/5dce64d391aba37dee0a1bcd.jpg"
}
```

### `SongRef`

A song reference is a [`Song`](#Song) object without external references.

```json
{
  "id": "5dce1fea7b880ace6d334de0",
  "title": "Joker & The Thief",
  "length": 269000
}
```
