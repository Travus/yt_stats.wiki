# Getting IDs
Most things in this REST API require one or more YouTube IDs. (Not to be confused with the [[API key|Home#getting-a-youtube-api-key]].) Getting these keys is mostly rather easy as most of them are located in the URL. This little section of the wiki will go over where to find the different YouTube IDs.

### Channel IDs
Channel IDs can mostly be retrieved from the channel URL:  
`https://www.youtube.com/channel/CHANNEL_ID_HERE`  
In some cases the channel URL will not have an ID. In these cases, it is simplest use the [[video endpoint|Video]] to retrieve the channel ID from a video on the channel.

### Playlist IDs
Playlist IDs can be retrieved from the playlist overview URL:  
`https://www.youtube.com/playlist?list=PLAYLIST_ID_HERE`  
They can also be retrieved from he URL of a video in a playlist:  
`https://www.youtube.com/watch?v=VIDEO_ID&index=1&list=PLAYLIST_ID_HERE`

### Video IDs
Video IDs can be retrieved from the URL of the video:  
`https://www.youtube.com/watch?v=VIDEO_ID_HERE`

### Comment and Reply IDs
Comment and reply IDs can be retrieved from the URL after clicking on the comment timestamp.
`https://www.youtube.com/watch?v=VIDEO_ID&lc=COMMENT_OR_REPLY_ID_HERE`  
Reply IDs start with the ID of their parent comment, then a dot (`.`), and another series of letters and numbers. Their ID is the entire series, including the parent comment's ID.

### Live Chat IDs
Live chat IDs can be retrieved using the [[stream endpoint|stream]] on scheduled or active livestreams. Once a livestream has ended, the live chat ID becomes unavailable. The YouTube API will also not provide chat events for ended streams, even with the live chat ID.