# Chat Endpoint
The video endpoint provides chat events from active or scheduled livestream chats. In order to get the live chat IDs required to query this endpoint, you need to use the [[stream endpoint|Stream]] on a livestream that ha not yet ended. Once a livestream ends the live chat becomes unavailable.

Below are examples of all the available chat events. Some events listed might not be visible depending on your permissions in the live chat. The `chat_owner`, `moderator`, `member`, and `verified` attributes of the user details objects are omitted if false. For the `ban` event, if the `ban_type` is `permanent` then the `ban_duration` is omitted.

Available chat events are: `chat_ended`, `message_deleted`, `new_member`, `membership_milestone`, `member_only_off`, `member_only_on`, `superchat`, `supersticker`, `message`, `tombstone`, `ban`, `unknown`.

---

## Authorization
In order to use this endpoint you will need to provide a YouTube Data v3 enabled key. The key can be added to the URL as a query parameter with the name `key` or in the header, also under the name `key`. See [[here|Home#getting-a-youtube-api-key]] for more information on how to get this key.

## Parameters
* `id` - Required, The [[Live Chat ID|Getting-IDs#live-chat-ids]] of an active livestream.
* `page` - Optional, The page token to continue displaying chat events from.

---

## Page Tokens
Page tokens are used by the YouTube API as a way to break responses with many items into multiple pages with responses. For instance, if a response can list a maximum of 50 items, but the full resource has 110 items, then the first response will list the first 50, and contain a page token for the next page. When requesting the resource again, and the page token is included, then the 51st to 100th items will be included, alongside another page token to the third page. If again requested with the new page token, then the third response will list the last 10 items, and no page token.

In most places, YouTube Stats abstracts page tokens away, and handles this for the end-user behind the scened. It will collect all the pages and return them all to the user in one response. However, with the YouTube live chat the page token works a bit differently. By default, YouTube supplies the most recent chat events, and a page token. If the request is sent again with the page token, then only newer chat events are returned. This means that there is no clear end to the live chat pages until the stream ends. As such, YouTube Stats cannot collect all the pages.

To deal with this, YouTube Stats forwards the token for the next page to the user. By supplying a page token in the URL query, YouTube Stats will collect chat events from the point the page token was given, and onwards. Pages can contain up to 2000 chat events, or end early if there are no further events. After that point a new request can be sent with the new page token to get new events, starting right after the last event of the previous request.

---

## Response
```json5
{
  "quota_usage": 5,                                           // The quota used by the request
  "chat_id": "Cg0KCy15bDdfVDFPTUkwKicKGFVDMW9wSFVydzhyd...",  // The ID of the live chat
  "next_page": "GMSV-NbL6_UCIPa28NnL6_UC",                    // Page token for the next page
  "suggested_cooldown": 5233,                                 // Suggested wait in milliseconds
  "chat_events": [                                            // Array of chat event objects
    {
      "id": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJwoYVUMxb3BIVX...",  // Chat event ID
      "type": "chat_ended",                                   // Chat event type
      "published_at": "2022-02-06T17:22:06.142276+00:00"      // Publish time in ISO 8601 format
    },
    {
      "id": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJwoYVUMxb3BIVX...",  // Chat event ID
      "type": "message_deleted",                              // Chat event type
      "published_at": "2022-02-06T17:22:06.142276+00:00",     // Publish time in ISO 8601 format
      "deleted_message": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJ...",  // ID of the deleted message
      "deleted_by": {                                         // User details for the moderator
        "user_name": "Travus",                                // User name
        "user_id": "UCsn6gKSp2XP64_PSFEnqVBg",                // User ID
        "user_channel_url": "http://www.youtube.com/c...",    // User channel URL
        "chat_owner": true,                                   // Bool on if user is channel owner
        "moderator": true,                                    // Bool on if user is moderator
        "member": true,                                       // Bool on if user is member
        "verified": true                                      // Bool on if user is verified
      }
    },
    {
      "id": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJwoYVUMxb3BIVX...",  // Chat event ID
      "type": "new_member",                                   // Chat event type
      "published_at": "2022-02-06T17:22:06.142276+00:00",     // Publish time in ISO 8601 format
      "message": "Travus become a member!",                   // The message text shown in chat
      "level": "Super Member",                                // The name of the membership tier
      "upgrade": false,                                       // Bool on if tier was upgraded
      "new_member": {                                         // User details for the new member
        "user_name": "Travus",                                // User name
        "user_id": "UCsn6gKSp2XP64_PSFEnqVBg",                // User ID
        "user_channel_url": "http://www.youtube.com/c...",    // User channel URL
        "chat_owner": false,                                  // Bool on if user is channel owner
        "moderator": false,                                   // Bool on if user is moderator
        "member": true,                                       // Bool on if user is member
        "verified": false                                     // Bool on if user is verified
      }
    },
    {
      "id": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJwoYVUMxb3BIVX...",  // Chat event ID
      "type": "memberships_gifted",                           // Chat event type
      "published_at": "2022-02-06T17:22:06.142276+00:00",     // Publish time in ISO 8601 format
      "message": "Travus gifted 5 sample memberships",        // The message text shown in chat
      "level": "Sample Membership Level",                     // The membership level gifted
      "count": 5,                                             // The amount of memberships gifted
      "gifted_by": {                                          // User details for the gift giver
        "user_name": "Travus",                                // User name
        "user_id": "UCsn6gKSp2XP64_PSFEnqVBg",                // User ID
        "user_channel_url": "http://www.youtube.com/c...",    // User channel URL
        "chat_owner": false,                                  // Bool on if user is channel owner
        "moderator": false,                                   // Bool on if user is moderator
        "member": true,                                       // Bool on if user is member
        "verified": false                                     // Bool on if user is verified
      }
    },
    {
      "id": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJwoYVUMxb3BIVX...",  // Chat event ID
      "type": "gift_membership_received",                     // Chat event type
      "published_at": "2022-02-06T17:22:06.142276+00:00",     // Publish time in ISO 8601 format
      "message": "User was gifted a membership by...",        // The message text shown in chat
      "level": "Sample Membership Level",                     // The membership level gifted
      "gifted_by_id": "UCsn6gKSp2XP64_PSFEnqVBg",             // User ID of the gift giver
      "gift_message_id": "LCC.CjgKDQoLRUx0MFlObTNCa2sqJ...",  // Chat message ID of the gift
      "recipient": {                                          // User details for the recipient
        "user_name": "Travus",                                // User name
        "user_id": "UCsn6gKSp2XP64_PSFEnqVBg",                // User ID
        "user_channel_url": "http://www.youtube.com/c...",    // User channel URL
        "chat_owner": false,                                  // Bool on if user is channel owner
        "moderator": false,                                   // Bool on if user is moderator
        "member": true,                                       // Bool on if user is member
        "verified": false                                     // Bool on if user is verified
      }
    },
    {
      "id": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJwoYVUMxb3BIVX...",  // Chat event ID
      "type": "membership_milestone",                         // Chat event type
      "published_at": "2022-02-06T17:22:06.142276+00:00",     // Publish time in ISO 8601 format
      "message": "Travus is a member for 6 months: Sample",   // The message text shown in chat
      "user_comment": "Sample",                               // The comment by the user
      "level": "Super Member",                                // The name of the membership tier
      "months": 6,                                            // Membership duration in months
      "member": {                                             // User details for the member
        "user_name": "Travus",                                // User name
        "user_id": "UCsn6gKSp2XP64_PSFEnqVBg",                // User ID
        "user_channel_url": "http://www.youtube.com/c...",    // User channel URL
        "chat_owner": false,                                  // Bool on if user is channel owner
        "moderator": false,                                   // Bool on if user is moderator
        "member": true,                                       // Bool on if user is member
        "verified": false                                     // Bool on if user is verified
      }
    },
    {
      "id": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJwoYVUMxb3BIVX...",  // Chat event ID
      "type": "member_only_off",                              // Chat event type
      "published_at": "2022-02-06T17:22:06.142276+00:00",     // Publish time in ISO 8601 format
      "ended_by": {                                           // User details for the moderator
        "user_name": "Travus",                                // User name
        "user_id": "UCsn6gKSp2XP64_PSFEnqVBg",                // User ID
        "user_channel_url": "http://www.youtube.com/c...",    // User channel URL
        "chat_owner": false,                                  // Bool on if user is channel owner
        "moderator": true,                                    // Bool on if user is moderator
        "member": true,                                       // Bool on if user is member
        "verified": false                                     // Bool on if user is verified
      }
    },
    {
      "id": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJwoYVUMxb3BIVX...",  // Chat event ID
      "type": "member_only_on",                               // Chat event type
      "published_at": "2022-02-06T17:22:06.142276+00:00",     // Publish time in ISO 8601 format
      "started_by": {                                         // User details for the moderator
        "user_name": "Travus",                                // User name
        "user_id": "UCsn6gKSp2XP64_PSFEnqVBg",                // User ID
        "user_channel_url": "http://www.youtube.com/c...",    // User channel URL
        "chat_owner": false,                                  // Bool on if user is channel owner
        "moderator": true,                                    // Bool on if user is moderator
        "member": true,                                       // Bool on if user is member
        "verified": false                                     // Bool on if user is verified
      }
    },
    {
      "id": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJwoYVUMxb3BIVX...",  // Chat event ID
      "type": "superchat",                                    // Chat event type
      "published_at": "2022-02-06T17:22:06.142276+00:00",     // Publish time in ISO 8601 format
      "message": "Sample superchat",                          // The superchat text
      "amount": 5.00,                                         // The value of the superchat
      "currency": "USD",                                      // The currency the value is in
      "sent_by": {                                            // User details for the sender
        "user_name": "Travus",                                // User name
        "user_id": "UCsn6gKSp2XP64_PSFEnqVBg",                // User ID
        "user_channel_url": "http://www.youtube.com/c...",    // User channel URL
        "chat_owner": false,                                  // Bool on if user is channel owner
        "moderator": false,                                   // Bool on if user is moderator
        "member": true,                                       // Bool on if user is member
        "verified": false                                     // Bool on if user is verified
      }
    },
    {
      "id": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJwoYVUMxb3BIVX...",  // Chat event ID
      "type": "supersticker",                                 // Chat event type
      "published_at": "2022-02-06T17:22:06.142276+00:00",     // Publish time in ISO 8601 format
      "amount": 5.00,                                         // The value of the supersticker
      "currency": "USD",                                      // The currency the value is in
      "sticker_id": "hippo_hype",                             // The ID of the sticker
      "alt_text": "Hippo character with stars growing i...",  // The alternate text of the sticker
      "sent_by": {                                            // User details for the sender
        "user_name": "Travus",                                // User name
        "user_id": "UCsn6gKSp2XP64_PSFEnqVBg",                // User ID
        "user_channel_url": "http://www.youtube.com/c...",    // User channel URL
        "chat_owner": false,                                  // Bool on if user is channel owner
        "moderator": false,                                   // Bool on if user is moderator
        "member": true,                                       // Bool on if user is member
        "verified": false                                     // Bool on if user is verified
      }
    },
    {
      "id": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJwoYVUMxb3BIVX...",  // Chat event ID
      "type": "message",                                      // Chat event type
      "published_at": "2022-02-06T17:22:06.142276+00:00",     // Publish time in ISO 8601 format
      "message": "Sample message",                            // The chat message text
      "author": {                                             // User details for the sender
        "user_name": "Travus",                                // User name
        "user_id": "UCsn6gKSp2XP64_PSFEnqVBg",                // User ID
        "user_channel_url": "http://www.youtube.com/c...",    // User channel URL
        "chat_owner": false,                                  // Bool on if user is channel owner
        "moderator": false,                                   // Bool on if user is moderator
        "member": false,                                      // Bool on if user is member
        "verified": false                                     // Bool on if user is verified
      }
    },
    {
      "id": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJwoYVUMxb3BIVX...",  // Chat event ID
      "type": "tombstone",                                    // Chat event type
      "published_at": "2022-02-06T17:22:06.142276+00:00"      // Publish time in ISO 8601 format
    },
    {
      "id": "LCC.CjgKDQoLLXlsN19UMU9NSTAqJwoYVUMxb3BIVX...",  // Chat event ID
      "type": "ban",                                          // Chat event type
      "published_at": "2022-02-06T17:22:06.142276+00:00",     // Publish time in ISO 8601 format
      "ban_type": "temporary",                                // Either 'permanent' or 'temporary'
      "ban_duration": 300,                                    // Duration in seconds if temporary
      "banned_user": {                                        // User details for the banned user
        "user_name": "Travus",                                // User name
        "user_id": "UCsn6gKSp2XP64_PSFEnqVBg",                // User ID
        "user_channel_url": "http://www.youtube.com/c...",    // User channel URL
        "chat_owner": false,                                  // Bool on if user is channel owner
        "moderator": false,                                   // Bool on if user is moderator
        "member": false,                                      // Bool on if user is member
        "verified": false                                     // Bool on if user is verified
      },
      "banned_by": {                                          // User details for the moderator
        "user_name": "Travus",                                // User name
        "user_id": "UCsn6gKSp2XP64_PSFEnqVBg",                // User ID
        "user_channel_url": "http://www.youtube.com/c...",    // User channel URL
        "chat_owner": false,                                  // Bool on if user is channel owner
        "moderator": true,                                    // Bool on if user is moderator
        "member": false,                                      // Bool on if user is member
        "verified": false                                     // Bool on if user is verified
      }
    },
    {
      "type": "unknown",                                      // Chat event type
      "event": {}                                             // Raw event from YouTube API
    }
  ]
}
```

> **Note:**
> Quota usage might not always be accurate. For normal use and most errors it will be, but in the event of unexpected errors or network failure, the reported amount may be inaccurate.
