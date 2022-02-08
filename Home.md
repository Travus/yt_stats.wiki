## YouTube Stats Wiki
Welcome to the YouTube Stats Wiki pages.  
This wiki should help you understand how to use this REST API.

### Getting a YouTube API Key
In order to use this REST API, you need to get yourself a YouTube Data API v3 enabled key.  
In order to get such a key, go to the [Google Developer Console](https://console.developers.google.com/) and create or select a project.  
Once you have a project selected, enable the [YouTube Data API v3](https://console.developers.google.com/apis/library/youtube.googleapis.com?id=125bab65-cfb6-4f25-9826-4dcc309bc508) library for the project.  
Once the API is enabled for the project, create an `API key` on the [credentials](https://console.developers.google.com/apis/credentials) page.  
With this new API key you can now use this REST API by supplying it to key field in your request headers.  

**Some things to keep in mind:**
* Make sure not to share your key with other people or places you don't trust.
* The YouTube Data v3 API has a default daily quota limit of 10.000 units.
* This REST API will return the amount of quota units used for every request.

> **Note:**
> Quota usage might not always be accurate. For normal use and most errors it will be, but in the event of unexpected errors or network failure, the reported amount may be inaccurate.

---

### Endpoints

**List of Endpoints:**
```text
/ytstats/v1/status
/ytstats/v1/channel?id=<ID>
/ytstats/v1/playlist?id=<ID>[&stats=(true|false)][&videos=(true|false)]
/ytstats/v1/video?id=<ID>[&stats=(true|false)]
/ytstats/v1/comments?id=<ID>
/ytstats/v1/stream?id=<ID>
/ytstats/v1/chat?id=<ID>[&page=<PAGE_TOKEN>]
```
All parameters inside square brackets `[]` are optional.  
Values inside angle brackets `<>` are placeholders for values.  
Values in parentheses `()` are a choice between the listed values and default to the first.  
For comment filtering in the comments endpoint, see [[the comments|Comments]] wiki page.

> **Note:**
> All endpoints except for the status endpoint also require your API key to be sent either in the URL query, or in the header under the parameter `key`. This is optional for the status endpoint to check the YouTube API status.

For information on the different endpoint responses please look at the corresponding wiki page for the endpoint you want more information on.  

**Endpoint specific wiki pages:**
* [[Status Endpoint|Status]]
* [[Channel Endpoint|Channel]]
* [[Playlist Endpoint|Playlist]]
* [[Video Endpoint|Video]]
* [[Comments Endpoint|Comments]]
* [[Stream Endpoint|Stream]]
* [[Chat Endpoint|Chat]]
