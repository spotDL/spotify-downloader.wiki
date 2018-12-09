## How to specify a custom folder where tracks should be downloaded?

If you don't want to download all the tracks to your default music folder
present in your home directory, you can use the `-f` option to specify
another directory.

**Example**
```
$ spotdl -s "ncs - spectre" -f "/home/user/Happy-Music/"
```
This works with both relative and absolute paths.

## Where is my `config.yml`?

Check out [Advanced-usage#config-file](https://github.com/ritiek/spotify-downloader/wiki/Advanced-usage#config-file).

## How to skip already downloaded tracks by default?

If there exists a track in your download directory with filename same as the
one being downloaded,the tool will prompt on whether to skip downloaded the
current track or overwrite the previously downloaded track. You can change this
behaviour by passing one of `prompt`, `skip, or `force` in the `--overwrite` argument.

**Example**
```
$ spotdl -l=/home/user/my_fav_tracks.txt --overwrite skip
```
This will automatically skip downloaded tracks which are already present in the
download directory.