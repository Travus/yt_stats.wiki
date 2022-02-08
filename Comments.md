# Comments Endpoint
The comments endpoint lists all comments and replies of a video. These can be filtered by sending various filters in the request body. More information on this in the section on filtering.

---

## Authorization
In order to use this endpoint you will need to provide a YouTube Data v3 enabled key. The key can be added to the URL as a query parameter with the name `key` or in the header, also under the name `key`. See [[here|Home#getting-a-youtube-api-key]] for more information on how to get this key.

## Parameters
* `id` - Required, The [[Video ID|Getting-IDs#video-ids]] of the video.

---

## Comment Filtering
In order to filter the comments and replies, you have to send a request body with a JSON array of filters along the get request to the API. If no body is sent, all comments and replies will be shown. If valid filters are sent, they are executed in order and the filtered results will be shown.

**Filter options:**  
`case_sensitive` - Boolean  
If upper and lower case should be considered. Applies to everything in this filter. Defaults to false when omitted.  
`match_any` - Boolean  
If only one or *all* of the contents / users must match. This is to say that if you filter for a user and 2 message contents, and set this field to true, you would match any message by the user, and any message with either of the two contents. If this remains false, you would only match messages sent by the one user that contain both contents you searched for. Defaults to false when omitted.  
`reductive` - Boolean  
If this field is set to true then this filter will further filter down the previous matches. If it remains false the filter will be additive instead, meaning that the filter will add new results to the current matches without removing existing matches. The first filter should always keep this false as there are no matches to filter to begin with. Defaults to false when omitted.  
`users` - Array of strings  
A list of usernames to filter comment authors against. If this flied is omitted no username matching will be done.  
`content` - Array of strings  
A list of substrings to filter comment messages against. This will match a comment if the value is contained in a comment, it does not have to match the whole comment, only a part of it. This means that you can for instance search for all comments containing a certain word. If this field is omitted then no content matching will be done.

**Sample Filter JSON:**
```json5
[
  {
    "case_sensitive": false,        // Not case-sensitive
    "match_any": true,              // Matching any comments with either text and all by the user
    "reductive":  false,            // Not reductive, this is the first (and only) filter
    "users": [
      "suspicious_user"             // Match all comments by the suspicious user
    ],
    "content":  [
      "X dies in the 6th book",     // Match all comments that have this spoiler
      "Y kills X in the 6th book"   // Match all comments that alternatively have this wording
    ]
  }
]
```
Further filtering could be added by adding more filter objects to the array, either reductive or additive. If consecutive filters are set to be reductive they will filter on the matched of the previous filter. If they are additive (reductive set to false) they will add their own matches to the matches of the previous filter.

---

## Response
```json5
{
  "quota_usage": 1,                                         // The quota used by the request
  "video_id": "zqfZs3Z7vy8",                                // The video ID the comments are on
  "comments": [                                             // List of matching comments and replies
    {
      "type": "comment",                                    // The result type: comment or reply
      "id": "UgiwmiEKYLXjvXgCoAEC",                         // The comment or reply ID
      "author_name": "TechnoSir",                           // The author name
      "author_id": "UCOeQef7VbetwlfZjDOKNZWw",              // The author's channel ID
      "author_channel_url": "http://www.youtube...",        // The author's channel URL
      "message": "great i learned so much",                 // The actual comment / reply message
      "likes": 1,                                           // The amount of likes it received
      "published_at": "2017-07-10T16:36:38.000Z",           // Publish time in ISO 8601 format
      "reply_count": 0                                      // The amount of replies (comments only)
    },
    {
      "type": "reply",                                      // The result type: comment or reply
      "id": "Ugjs2QfCHWX0wngCoAEC.8UqOmndnePh8UqQ7oFTbKB",  // The comment or reply ID
      "parent_id": "Ugjs2QfCHWX0wngCoAEC",                  // The parent comment's ID (reply only)
      "author_name": "Malene Simonsen",                     // The author name
      "author_id": "UCJfQLuzZesfUggPnMT9APbw",              // The author's channel ID
      "author_channel_url": "http://www.youtube...",        // The author's channel URL
      "message": "I mean, it depends on what kind of...",   // The actual comment / reply message
      "likes": 2,                                           // The amount of likes it received
      "published_at": "2017-07-10T16:58:33.000Z"            // Publish time in ISO 8601 format
    }
  ]
}
```

> **Note:**
> Quota usage might not always be accurate. For normal use and most errors it will be, but in the event of unexpected errors or network failure, the reported amount may be inaccurate.
