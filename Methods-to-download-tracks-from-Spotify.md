## Instructions for Downloading Songs

### Download by Name

For example

- We want to download Fade by Alan Walker,
simply run `python3 spotdl.py --song "alan walker fade"`.

- The script will automatically look for the best matching song and
download it in the folder `Music/` placed in the root directory of the code base.

- It will now convert the song to an mp3 and try to fix meta-tags
and album-art by looking up on Spotify.

### Download by Spotify Link (Recommended)

For example

- We want to download the same song (i.e: Fade by Alan Walker) but using
Spotify Link this time that looks like  `https://open.spotify.com/track/2lfPecqFbH8X4lHSpTxt8l`,
you can copy it from your Spotify desktop or mobile app by right clicking
or long tap on the song and copy HTTP link.

- Run `python3 spotdl.py --song https://open.spotify.com/track/2lfPecqFbH8X4lHSpTxt8l`,
it should download Fade by Alan Walker.

- Just like before, it will again convert the song to an mp3 but since we used
a Spotify HTTP link, the script is guaranteed to fetch the correct meta-tags and album-art.

### Download by File

For example

- We want to download `Fade by Alan Walker`, `Sky High by Elektromania`
and `Fire by Elektromania` just using a single command.

Let's suppose, we have the Spotify link for only `Fade by Alan Walker` and
`Fire by Elektromania`.

No problem!

- Just make a `list.txt` in the same folder as the script and add all the
songs you want to download, in our case it is

(if you are on Windows, just edit `list.txt` -
i.e `C:\Python36\spotify-downloader-master\list.txt`)

```
https://open.spotify.com/track/2lfPecqFbH8X4lHSpTxt8l
elektromania sky high
https://open.spotify.com/track/0fbspWuEdaaT9vfmbAZr1C
```

- Now pass `--list=list.txt` to the script, i.e `python3 spotdl.py --list=list.txt`
and it will start downloading songs mentioned in `list.txt`.

- You can stop downloading songs by hitting `ctrl+c`, the script will automatically
resume from the song where you stopped it the next time you want to download
the songs present in `list.txt`.

- Songs that are already downloaded will prompt you to overwrite or skip. This behavior can be changed by
passing `--overwrite {prompt,skip,force}`.

### Download by Playlist Link

- You can copy the Spotify URL of the playlist and pass it in `--playlist` option.
Note: This method works for public as well as private playlists.

For example

- `python3 spotdl.py --playlist https://open.spotify.com/user/nocopyrightsounds/playlist/7sZbq8QGyMnhKPcLJvCUFD`

- The script will load all the tracks from the playlist into `<playlist_name>.txt`

- Then you can simply run `python3 spotdl.py --list=<playlist_name>.txt`
to download all the tracks.

### Download by Album Link

- You can copy the Spotify URL of the album and pass it in `--album` option.

For example

- `python3 spotdl.py --album https://open.spotify.com/album/499J8bIsEnU7DSrosFDJJg`

- The script will load all the tracks from the album into `<album_name>.txt`

- Then you can simply run `python3 spotdl.py --list=<album_name>.txt`
to download all the tracks.

### Download by Username

- You can also load songs using Spotify username if you don't have the playlist URL.
(Open profile in Spotify, click on the three little dots below name,
"Share", "Copy to clipboard", paste last numbers or text into command-line:
`https://open.spotify.com/user/0123456790`)

- Try running `python3 spotdl.py -u <your_username>`, it will (only) show all your
public playlists (which excludes collaborative and private playlists).

- Once you select the one you want to download, the script will load all the tracks
from the playlist into `<playlist_name>.txt`.

- Run `python3 spotdl.py --list=<playlist_name>.txt` to download all the tracks.

### Specify the Target Directory

If you don't want to download all the songs to the `Music/` folder relative to the
`spotdl.py` script, you can use the `-f`/`--folder` option.
E.g. `python3 spotdl.py -s "adele hello" -f "/home/user/Music/"`.
This works with both relative and absolute paths.

