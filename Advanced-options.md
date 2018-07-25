### Specify the Target Directory

If you don't want to download all the songs to the `Music/` folder relative to the
`spotdl.py` script, you can use the `-f`/`--folder` option.
E.g. `python3 spotdl.py -s "adele hello" -f "/home/user/Music/"`.
This works with both relative and absolute paths.

## Config File

At first run, this tool will generate a `config.yml` in root directory
of the code base with default options. You can then modify `config.yml`
to override any default options.

Also note that config options are overridden by command-line arguments.

If you want to use custom `.yml` configuration instead of the default one, you can use `-c`/`--config` option.
E.g. `python3 spotdl.py -s "adele hello" -c "/home/user/customConfig.yml"`

## Set YouTube API Key

By default this tool will scrape YouTube to fetch for matching video tracks.
However, you can optionally use YouTube API for faster response time.
To do this, [generate your API key](https://developers.google.com/youtube/registering_an_application)
and then set it in your `config.yml`.

## [Docker Image](https://hub.docker.com/r/ritiek/spotify-downloader/)
[![Docker automated build](https://img.shields.io/docker/automated/jrottenberg/ffmpeg.svg)](https://hub.docker.com/r/ritiek/spotify-downloader)
[![Docker pulls](https://img.shields.io/docker/pulls/ritiek/spotify-downloader.svg)](https://hub.docker.com/r/ritiek/spotify-downloader)

We also provide the latest docker image on [DockerHub](https://hub.docker.com/r/ritiek/spotify-downloader/).

- Pull (or update) the image with `docker pull ritiek/spotify-downloader`.

- Run it with `docker run --rm -it -v $(pwd):/music ritiek/spotify-downloader <arguments>`.

- The container will download music and write tracks in your current working directory.

**Example - Downloading a Playlist**

```
$ docker run --rm -it -v $(pwd):/music ritiek/spotify-downloader -p https://open.spotify.com/user/nocopyrightsounds/playlist/7sZbq8QGyMnhKPcLJvCUFD
$ docker run --rm -it -v $(pwd):/music ritiek/spotify-downloader -l ncs-releases.txt
```

## Vagrant box

If you have struggle setting this up in a Vagrant box, [**@csimpi**](https://github.com/csimpi) has posted very detailed instructions [here](https://github.com/ritiek/spotify-downloader/issues/294#issuecomment-400155361).

