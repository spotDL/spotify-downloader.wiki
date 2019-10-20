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
behaviour by passing one of `prompt`, `skip`, or `force` in the `--overwrite` argument.

**Example**
```
$ spotdl -l=/home/user/my_fav_tracks.txt --overwrite skip
```
This will automatically skip downloaded tracks which are already present in the
download directory.

## I get this `youtube-dl` error all of a sudden?

Also see [#488](https://github.com/ritiek/spotify-downloader/issues/488),
[#484](https://github.com/ritiek/spotify-downloader/issues/484),
[#466](https://github.com/ritiek/spotify-downloader/issues/466),
[#433](https://github.com/ritiek/spotify-downloader/issues/433),
[#399](https://github.com/ritiek/spotify-downloader/issues/399),
[#388](https://github.com/ritiek/spotify-downloader/issues/388),
[#385](https://github.com/ritiek/spotify-downloader/issues/385),
[#341](https://github.com/ritiek/spotify-downloader/issues/341).

Usually youtube-dl devs have already published a fix on PyPI by the time you realize this error.
You can update your `youtube-dl` installation with:
```
$ pip3 install youtube-dl -U
```
In case this still doesn't fix it for you and the above linked issues are not of any help either,
feel free to open a new issue. It would be a good idea to bring this problem to light in the community.

## I get this error: ```ssl.SSLError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed```?

If you're on OS X, see https://stackoverflow.com/questions/42098126/mac-osx-python-ssl-sslerror-ssl-certificate-verify-failed-certificate-verify.

If you're still getting the same error, also try running:
```
$ pip3 install --upgrade certifi
```

For related OS X issues, see
[#125](https://github.com/ritiek/spotify-downloader/issues/125)
[#143](https://github.com/ritiek/spotify-downloader/issues/143)
[#214](https://github.com/ritiek/spotify-downloader/issues/214)
[#245](https://github.com/ritiek/spotify-downloader/issues/245)
[#443](https://github.com/ritiek/spotify-downloader/issues/443)
[#480](https://github.com/ritiek/spotify-downloader/issues/480)
[#515](https://github.com/ritiek/spotify-downloader/issues/515).

If you're on a Linux based distro, check out
[#480](https://github.com/ritiek/spotify-downloader/issues/480#issuecomment-495092616) for possible solutions.