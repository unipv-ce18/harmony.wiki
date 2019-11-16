> This section is in a transient state and some details like variant selection and media chunking still need to be
> clarified.

The server is required to push-notify the web application about the state of running jobs like on-demand transcoding.
Notifications can be implemented using SSE or WebSockets; the latter is full-duplex and we can use it to:

- Request access to stream variant URLs for a given recording by ID, a recording can have variants at different
  bitrates;
- Since not all variants can be available (not yet transcoded) at a given time, the server pushes to the client status
  updates about the running transcoding jobs of interest;
- The player can request EME keys to decrypt the streams selected for playback.

## Protocol

A secure WebSocket endpoint is available at `wss://{API_PATH}/md`, interchanged messages are serialized JSON objects,
a `_m` field present in all messages identify one of the types explained below.

> Like all the other service API calls, token **bearer authentication is required to access the socket**, the HTTP
> header can be passed during the WebSocket handshake.

### Client `fetch` message

A `fetch` message is sent by the client to obtain the multimedia URLs of the object to be played in a `media` message.
For now only audio is supported but the `cat` category field can be used in the future to request different types of
media.

```json
{
  "_m": "fetch",
  "ent": { "cat": "music", "id": "[RECORDING_OR_VIDEO_ID]" },
  "encode": true,
  "notify": true
}
```

The optional "encode" field, if set to true, will immediately start transcoding of any non-already available stream
variant.

The optional "notify" field tells the server to send `media` delta messages if the progress of a variant being processed
is updated or switches to ready.

### Server `media` message

This message is sent by the server in response to `fetch`, it contains a list of streams linked to the media ID (1 for
audio but can be more for video) and bitrate variants.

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

`"delta": true` messages are sent when the client requests them using `"notify": true` in a `fetch`: they only contain
streams and variants that were updated since the last `media` message for the same entity. The server will stop sending
messages when all variants being processed switch to the "ready" state.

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
