# Channel Endpoint
The channel endpoint shows information and statistics about YouTube channels.

---

## Authorization
In order to use this endpoint you will need to provide a YouTube Data v3 enabled key. The key can be added to the URL as a query parameter with the name `key` or in the header, also under the name `key`. See [[here|Home#getting-a-youtube-api-key]] for more information on how to get this key.

## Parameters
* `id` - Required, Between 1 and 50 comma separated [[Channel IDs|Getting-IDs#channel-ids]].

---

## Response
```json5
{
  "quota_usage": 1,                                     // The quota used by the request
  "channels": [                                         // Channel array, one per provided ID
    {
      "id": "UCBR8-60-B28hp2BmDPdntcQ",                 // The channel ID
      "title": "YouTube",                               // The channel name
      "description": "Welcome to YouTube's Spot...",    // The channel description
      "thumbnail": "https://yt3.ggpht.com/a/AGF...",    // A link to the channel thumbnail
      "country": "US",                                  // ISO Alpha-2 country code for the channel
      "uploads_playlist": "UUBR8-60-B28hp2BmDPdntcQ",   // The ID of a playlist of all the uploads
      "view_count": 1994674851,                         // The amount of cumulative video views
      "hidden_subscriber_count": false,                 // If the subscriber count is hidden
      "subscriber_count": 29200000,                     // The subscriber count (Rounded by YouTube)
      "video_count": 308                                // The amount of videos public on the channel
    }
  ]
}
```

> **Note:**
> Quota usage might not always be accurate. For normal use and most errors it will be, but in the event of unexpected errors or network failure, the reported amount may be inaccurate.
