1. Playlists should update themselves within 100 milliseconds after a song is added.
2. Playlists shall contain no more than 100 songs at once.
3. This application shall support use by an Android phone running Android 5.0 or later. 
4. Users shall not be able to contribute to more than one playlist at a time.
5. Hosts shall have the ability to kick or ban users for ~~5 minutes, an hour, a day, a week, or permanently~~ _as long as they want._
6. Hosts shall be able to set a ~~six~~ _four_ digit passcode to lock their playlist.


Written explanation about how your architectural design addresses NFRs. 
Refer to illustrations whenever possible to clarify your arguments.

1. A listener in the app waits for a change on the server so it can update immediately.
The playlists are updated instantly, but 100 milliseconds is a planned limit before we conclude that there’s an error with adding a song.
2. Add a counter to limit the ability for all users to add new songs once a playlist reaches 100.
3. Must support minimum API level.
4. Our interface design only allows a user to be viewing one playlist at a time.
5. Each playlist has a blacklist the host can add and remove users from.
6. Completed in Sprint 2. When creating a playlist, the user has the option of setting a passcode, and must remember that passcode to access the playlist.
