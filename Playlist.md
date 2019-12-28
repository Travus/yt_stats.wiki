# Playlist Endpoint
The playlist endpoint gives information on between 1 and 50 playlists and can provide statistics on its contents. Examples of this are total duration and views, most, least and average likes, and more. It can also provide a overview of statistics on a per-video basis for all videos in the playlist such as every video's title, views, duration, likes, and more.

---

## Parameters
* `key` - Required, YouTube Data v3 enabled key. See [here](Home.md#getting-a-youtube-api-key) for more information.
* `id` - Required, Between 1 and 50 comma separated [Playlist IDs](Getting-IDs.md#playlist-ids).
* `videos` - Optional, Boolean on if per-video statistics are wanted. Defaults to true.
* `stats` - Optional, Boolean on if overall statistics are wanted. Defaults to true.

> **Note:** If both videos and stats are set to false the playlist contents are not queried at all, this saves some time and quota, specially for larger playlists. Otherwise quota and time cost goes up in 50 video intervals.

---

## Response
```json5
{
  "quota_usage": 25,                                          // The quota used by the request
  "playlists": [                                              // Playlist array, one per provided ID
    {
      "id": "PLpjK416fmKwR-wFOaITVZ4Ktx2-mm2qp7",             // Playlist ID
      "title": "Featured Videos",                             // Playlist name
      "description": "New inspiring (and educational)...",    // Playlist description
      "published_at": "2014-04-15T17:55:03.000Z",             // Publish time in ISO 8601 format
      "thumbnail": "https://i.ytimg.com/vi/zCO8QOrz0b4...",   // A link to the playlist thumbnail
      "total_videos": 96,                                     // Total videos, includes private etc.
      "video_stats": {                                        // Overall stats, omitted if stats=false
        "available_videos": 93,                               // Non-private and non-deleted videos
        "total_length": 24021,                                // Combined length in seconds
        "total_views": 15321722,                              // Combined views of all videos
        "longest_video": "6R6UO_a34FM",                       // Overall statistics
        "longest_video_duration": 1205,                       // Overall statistics
        "shortest_video": "pnXNn3bjfx8",                      // Overall statistics
        "shortest_video_duration": 74,                        // Overall statistics
        "average_video_duration": 258,                        // Overall statistics
        "most_viewed_video": "1b3W_muI2r8",                   // Overall statistics
        "most_views": 1892344,                                // Overall statistics
        "least_viewed_video": "aqkkWsaDMUI",                  // Overall statistics
        "least_views": 3890,                                  // Overall statistics
        "average_views": 164749,                              // Overall statistics
        "most_liked_video": "6R6UO_a34FM",                    // Overall statistics
        "most_likes": 12351,                                  // Overall statistics
        "least_liked_video": "dPGq4SB04iQ",                   // Overall statistics
        "least_likes": 61,                                    // Overall statistics
        "average_likes": 864,                                 // Overall statistics
        "most_disliked_video": "6R6UO_a34FM",                 // Overall statistics
        "most_dislikes": 480,                                 // Overall statistics
        "least_disliked_video": "CnoE4WY0UG4",                // Overall statistics
        "least_dislikes": 0,                                  // Overall statistics
        "average_dislikes": 45,                               // Overall statistics
        "most_commented_video": "6R6UO_a34FM",                // Overall statistics
        "most_comments": 1695,                                // Overall statistics
        "least_commented_video": "CnoE4WY0UG4",               // Overall statistics
        "least_comments": 7,                                  // Overall statistics
        "average_comments": 108                               // Overall statistics
      },
      "videos": [                                             // Video stats, omitted if videos=false
        {                                                     // Array has one object per video
          "id": "zqfZs3Z7vy8",                                // Video ID
          "title": "Tips to Creating Great Content ft H...",  // Video name
          "description": "Henry Reich from minutephysic...",  // Video description
          "published_at": "2017-07-10T16:30:01.000Z",         // Publish time in ISO 8601 format
          "thumbnail": "https://i.ytimg.com/vi/zqfZs3Z7...",  // A link to the video thumbnail
          "channel_id": "UCkRfArvrzheW2E7b6SVT7vQ",           // Video author channel ID
          "duration": 238,                                    // Video duration in seconds
          "view_count": 14148,                                // Video statistics
          "like_count": 427,                                  // Video statistics
          "dislike_count": 16,                                // Video statistics
          "comment_count": 49                                 // Video statistics
        }
      ]
    }
  ]
}
```

> **Note:**
> Quota usage might not always be accurate. For normal use and most errors it will be, but in the event of unexpected errors or network failure, the reported amount may be inaccurate.
