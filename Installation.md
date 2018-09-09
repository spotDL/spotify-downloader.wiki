## Debian-like GNU/Linux & macOS

spotify-downloader v1.0.0 is now available on PyPi! You can install it using pip.
```
$ pip install -U spotdl
```

**Important:** if you have installed both Python 2 and 3, the `pip` command
could invoke an installation for Python 2. To see which Python version `pip`
refers to, try `pip -V`. If it turns out `pip` is your Python 2 pip, try
`pip3 install -U spotdl` instead.

You'll also need to install FFmpeg for conversion
(use `--avconv` if you'd like to use that instead):

Debian-like GNU/Linux:

```
$ sudo apt-get install ffmpeg
```

macOS:

```
$ brew install ffmpeg --with-libmp3lame --with-libass --with-opus --with-fdk-aac
```

If FFmpeg does not install correctly, you may have to build it from source.
For more info see https://trac.ffmpeg.org/wiki/CompilationGuide.

## Windows

Assuming you have Python 3
([preferably v3.6 or above to stay away from Unicode errors](https://stackoverflow.com/questions/30539882/whats-the-deal-with-python-3-4-unicode-different-languages-and-windows)) already installed and in PATH.

Open `cmd` and type `pip install -U spotdl` to install spotify-downloader.
The same note about `pip` as for Debian, Ubuntu, Linux & Mac applies.

## Docker Image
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

If you have struggle setting this up in a Vagrant box, [@csimpi](https://github.com/csimpi) has posted very detailed instructions [here](https://github.com/ritiek/spotify-downloader/issues/294#issuecomment-400155361).