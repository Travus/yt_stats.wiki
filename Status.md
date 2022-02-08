# Status Endpoint
The status endpoint shows information relating to the REST API, as well as the current status of the YouTube API if a YouTube key is supplied. If no YouTube key is supplied the REST API information will still work, the YouTube response will simply return a `keyMissing` error.

---

## Authorization
When using this endpoint you can provide a YouTube Data v3 enabled key to check the YouTube API status. The key can be added to the URL as a query parameter with the name `key` or in the header, also under the name `key`. See [[here|Home#getting-a-youtube-api-key]] for more information on how to get this key. For this endpoint, the key is optional.

---

## Response
```json5
{
  "quota_usage": 1,           // The quota used by the request
  "version": "v1",            // The current version of the running API
  "uptime": 512,              // The current uptime in seconds
  "youtube_status": {
    "status_code": 200,       // Response code returned by YouTube
    "status_message": "OK"    // The Status message returned by YouTube
  }
}
```

> **Note:**
> Quota usage might not always be accurate. For normal use and most errors it will be, but in the event of unexpected errors or network failure, the reported amount may be inaccurate.
