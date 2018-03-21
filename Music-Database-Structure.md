File: **music_db.db**

***

Table _**folders**_:

This contains the userdefined base folders like _Music_, _Audiobook_, _Radios_ etc.


* `id (int)`: autoincremented id
* `name (text)`: the name of the folder
* `path (text)`: the absolute path where the files are stored. Has to end with a trailing slash.

***

Table _**music**_:

This contains the tags and paths of the files


* `id (int)`: autoincremented id
* `artist (text)`: the artist of the track
* `album (text)`: the album of the track
* `title (text)`: the title of the track
* `length (int)`: the length of the track
* `filepath (text)`: the relative path of the track (eg. E/Example/). Has to end with a trailing slash.
* `filename (text)`: the filename of the track (eg. example.mp3)
* `folder (text)`: one of the base-folders
* `genre (text)`: the genre of the track
* `track (int)`: the tracknumber
* `local (int)`: unused

***

Table _**coverart**_:

This contains the coverarts of the tracks.


* `id (int)`: id is the same as the one of the track
* `picture (blob)`: binary of the image