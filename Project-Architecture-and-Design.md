# Summary

OpenTogetherTube uses full-stack JavaScript. Vue is used on the front end, and node is used on the back end. The front end communicates with the back end via API requests and web sockets. Redis is used to store room state across server restarts, and postgres is used to store permanent rooms and cache video metadata for quicker retrieval.

# Rooms

Users can create and enter rooms to watch videos in. Each room has

* title
* description
* visibility setting
* currently playing video
* list of users
* video queue
* video queue mode

When a user navigates to a room's page, they automatically join the room by initiating a web socket connection. There is no limit to the number of users in a room. There is no limit to how many videos can be in the video queue.

All users have the permission to play, pause, skip, reorder videos in the queue, add new videos to the queue, and change room settings.

The video queue mode describes how the video queue should behave. Manual mode leaves the order up to the user. Vote mode sorts the video queue based on the number of user votes in descending order.

Rooms with public visibility are visible in the public room list, and rooms set to unlisted or private are not visible in the public room list.

# Add Previews

Under the "Add" tab in each room is a text box that takes any input. This input is used to generate an add preview. Add previews a list of 1 or more videos that a user can add to the video queue.

Add previews are generated upon user request. Valid URLs are automatically submitted to generate an add preview, and all other requests are treated as Youtube search queries, and require the user to explicitly request the add preview, either by clicking the "search" button, or by pressing enter. 

Add previews can be generated for these queries:

* Youtube video URLs
* Youtube playlist URLs
* Youtube channel URLs
* Youtube search queries
* Vimeo video URLs
* Dailymotion video URLs

Video metadata consists of

* title
* description
* thumbnail URL
* length (in seconds)

## Metadata Retrieval `infoextract.js`

When generating an add preview, video metadata must be obtained. To speed up metadata retrieval and to not waste precious Youtube API quota, all video metadata is cached in postgres.

This is the metadata retrieval process for each video.

1. Check cache, if found and no fields are missing, return the metadata.
2. Obtain missing metadata fields.
3. Store new metadata in postgres.
4. Return the metadata.

## Caching

Currently, only video metadata and Youtube search queries are cached.

Youtube search queries are only cached for 24 hours in redis.

Video metadata is refreshed after 30 days if the original cache was more than 7 days ago, otherwise it's refreshed after 7 days. Video metadata is **not** refreshed autonomously, but only after a user requests an add preview that requires the video's metadata. Video length is not refreshed because that doesn't change.

Youtube playlists and channels are **not** cached.