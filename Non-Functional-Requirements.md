1. Playlists should update themselves within 100 milliseconds after a song is added.
2. Playlists shall contain no more than 100 songs at once.
3. This application shall support use by an Android phone running Android 5.0 or later. 
4. Users shall not be able to contribute to more than one playlist at a time.
5. Hosts shall have the ability to kick or ban users for ~~5 minutes, an hour, a day, a week, or permanently~~ _as long as they want._
6. Hosts shall be able to set a ~~six~~ _four_ digit passcode to lock their playlist.


Written explanation about how your architectural design addresses NFRs. 
Refer to illustrations whenever possible to clarify your arguments.

1. A listener in the app waits for a change on the server so it can update immediately.
2. Max size of 100 in Playlist.songs
3. 
4. (no)
5. Each playlist has a blacklist the host can add and remove users from.
6. (this is functional?)