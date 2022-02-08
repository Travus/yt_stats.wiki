# Stream Endpoint
The video endpoint provides information of between 1 and 50 livestreams. This shows their scheduled and actual start times, and end time, the live chat ID if the stream is active or scheduled, the amount of concurrent viewers for active streams, ands the status. The stream status is one of; `scheduled`, `live`, `ended`, and `video`. Note that the `video` status means that the provided ID was for a video, and not a stream.

---

## Authorization
In order to use this endpoint you will need to provide a YouTube Data v3 enabled key. The key can be added to the URL as a query parameter with the name `key` or in the header, also under the name `key`. See [[here|Home#getting-a-youtube-api-key]] for more information on how to get this key.

## Parameters
* `id` - Required, Between 1 and 50 comma separated [[Video IDs|Getting-IDs#video-ids]].

---

## Response
```json5
{
  "quota_usage": 1,                                          // The quota used by the request
  "streams": [                                               // Array with stats for all streams
    {
      "id": "Qj9Ck1c3Zg0",                                   // The video ID of the stream
      "status": "ended",                                     // The status of a past stream
      "scheduled_start_time": "2019-11-10T20:30:00.000Z",    // Scheduled time in ISO 8601 format
      "start_time": "2019-11-10T20:34:05.574Z",              // Start time in ISO 8601 format
      "end_time": "2019-11-10T22:38:32.000Z"                 // End time in ISO 8601 format
    },
    {
      "id": "p8X1bBm0AnY",                                   // The video ID of the stream
      "status": "live",                                      // The status of an active stream
      "scheduled_start_time": "2020-01-10T20:30:00.000Z",    // Scheduled time in ISO 8601 format
      "start_time": "2020-01-10T20:34:22.160Z",              // Start time in ISO 8601 format
      "concurrent_viewers": 75,                              // The current amount of active viewers
      "chat_id": "Cg0KC3A4WDFiQm0wQW5ZKicKGFVDcWFJWmNjN..."  // Live chat ID for the livestream
    },
    {
      "id": "sUoLAf1FjKs",                                   // The video ID of the stream
      "status": "scheduled",                                 // The status of a scheduled stream
      "scheduled_start_time": "2020-01-12T23:30:00.000Z",    // Scheduled time in ISO 8601 format
      "chat_id": "Cg0KC3NVb0xBZjFGaktzKicKGFVDcWFJWmNjN..."  // Live chat ID for the livestream
    },
    {
      "id": "C5ZXqThErwk",                                   // The video ID of the video
      "status": "video"                                      // The status of a normal video
    }
  ]
}
```

> **Note:**
> Quota usage might not always be accurate. For normal use and most errors it will be, but in the event of unexpected errors or network failure, the reported amount may be inaccurate.
