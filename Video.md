# Video Endpoint
The video endpoint provides information of between 1 to 50 videos and can even calculate overall statistics between the provided videos, such as total views, duration, most, least and average likes and more. It Also provides per-video statistics on views, duration, likes, and more.

---

## Parameters
* `key` - Required, YouTube Data v3 enabled key. See [here](Home.md#getting-a-youtube-api-key) for more information.
* `id` - Required, Between 1 and 50 comma separated [Video IDs](Getting-IDs.md#video-ids).
* `stats` - Optional, Boolean on if overall statistics are wanted. Defaults to false.

---

## Response
```json5
{
  "quota_usage": 7,                                     // The quota used by the request
  "video_stats": {                                      // Overall stats, omitted if stats=false
    "available_videos": 2,                              // Non-private and non-deleted videos
    "total_length": 514,                                // Combined length in seconds
    "total_views": 28617,                               // Combined views of all videos
    "longest_video": "zCO8QOrz0b4",                     // Overall statistics
    "longest_video_duration": 276,                      // Overall statistics
    "shortest_video": "zqfZs3Z7vy8",                    // Overall statistics
    "shortest_video_duration": 238,                     // Overall statistics
    "average_video_duration": 257,                      // Overall statistics
    "most_viewed_video": "zCO8QOrz0b4",                 // Overall statistics
    "most_views": 14469,                                // Overall statistics
    "least_viewed_video": "zqfZs3Z7vy8",                // Overall statistics
    "least_views": 14148,                               // Overall statistics
    "average_views": 14308,                             // Overall statistics
    "most_liked_video": "zCO8QOrz0b4",                  // Overall statistics
    "most_likes": 464,                                  // Overall statistics
    "least_liked_video": "zqfZs3Z7vy8",                 // Overall statistics
    "least_likes": 427,                                 // Overall statistics
    "average_likes": 445,                               // Overall statistics
    "most_disliked_video": "zqfZs3Z7vy8",               // Overall statistics
    "most_dislikes": 16,                                // Overall statistics
    "least_disliked_video": "zCO8QOrz0b4",              // Overall statistics
    "least_dislikes": 10,                               // Overall statistics
    "average_dislikes": 13,                             // Overall statistics
    "most_commented_video": "zCO8QOrz0b4",              // Overall statistics
    "most_comments": 77,                                // Overall statistics
    "least_commented_video": "zqfZs3Z7vy8",             // Overall statistics
    "least_comments": 49,                               // Overall statistics
    "average_comments": 63                              // Overall statistics
  },
  "videos": [                                           // Array with per-video stats for all videos
    {
      "id": "zqfZs3Z7vy8",                              // Video ID
      "title": "Tips to Creating Great Content ft...",  // Video name
      "description": "Henry Reich from minutephys...",  // Video description
      "published_at": "2017-07-10T16:30:01.000Z",       // Publish time in ISO 8601 format
      "thumbnail": "https://i.ytimg.com/vi/zqfZs3...",  // A link to the video thumbnail
      "channel_id": "UCkRfArvrzheW2E7b6SVT7vQ",         // Video author channel ID
      "duration": 238,                                  // Video duration in seconds
      "view_count": 14148,                              // Video statistics
      "like_count": 427,                                // Video statistics
      "dislike_count": 16,                              // Video statistics
      "comment_count": 49                               // Video statistics
    },
    {
      "id": "zCO8QOrz0b4",                              // Video ID
      "title": "How To Decode Your Video's Audien...",  // Video name
      "description": "Dive deeper into the audien...",  // Video description
      "published_at": "2017-07-05T17:53:19.000Z",       // Publish time in ISO 8601 format
      "thumbnail": "https://i.ytimg.com/vi/zCO8QO...",  // A link to the video thumbnail
      "channel_id": "UCkRfArvrzheW2E7b6SVT7vQ",         // Video author channel ID
      "duration": 276,                                  // Video duration in seconds
      "view_count": 14469,                              // Video statistics
      "like_count": 464,                                // Video statistics
      "dislike_count": 10,                              // Video statistics
      "comment_count": 77                               // Video statistics
    }
  ]
}
```

> **Note:**
> Quota usage might not always be accurate. For normal use and most errors it will be, but in the event of unexpected errors or network failure, the reported amount may be inaccurate.
