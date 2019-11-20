This living document aims to define the interface between the Harmony web application and its backend.
The specification is by no way fixed and can change to accommodate for additional requirements and implementation
problems that may incur down the line.

The interface consists of a JSON based REST API to retrieve profile and media information and a WebSocket endpoint for
the player itself.

- **[Authentication](API-Authentication)**
  - [Token usage](API-Authentication#token-usage)
  - [Failed logins](API-Authentication#failed-logins)

- **[Entity Reference](API-Entity-Reference)**

- **[Search](API-Search)**
  - [`/search` — Database search](API-Search)

- **[User data](API-User-data)**
  - [`/user/<id>` — User information](API-User-data#get-user-information)
  - [`/user/<id>/library` — Library](API-User-data#user-library)
  - [`/home` — Home screen](API-User-data#home-screen-data)
  - [`/feed` — Activity feed](API-User-data#activity-feed)

- **[Media information](API-Media-information)**
  - [`/artist/<id>` — Artists](API-Media-information#obtaining-artist-information)
  - [`/release/<id>` — Releases](API-Media-information#obtaining-release-information)
  - [`/recording/<id>` — Recordings](API-Media-information#obtaining-recording-information)

- **[Media Delivery WebSocket](API-Media-Delivery-WebSocket)**

# Schema

All API access in production is to be over HTTPS, however cleartext HTTP can be used in development builds.
The endpoint may vary and should be a configurable option at build time of the frontend, a default value can be `http://localhost/api/v1/` during development.

All data is sent and received as JSON.
