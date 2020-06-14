**DEPRECATED: The documentation has moved to https://spotdl.readthedocs.io/en/latest/home.html**

**This wiki is now kept for legacy reasons.**

----------

## Debian-like GNU/Linux & macOS

spotify-downloader is on PyPI! You can install it using pip.
However, note that the program only supports Python 3.6+.
```
$ pip install -U spotdl
```

**IMPORTANT:** if you have both Python 2 and 3 installed, the `pip` command
could invoke an installation for Python 2. To see which Python version `pip`
refers to, try `pip -V`. If it turns out `pip` is your Python 2 pip, try
`pip3 install -U spotdl` instead.

You'll also need to install FFmpeg for conversion.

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

Assuming you have Python 3.6 already installed and in PATH.

Open `cmd` and type `pip install -U spotdl` to install spotify-downloader.
The same note about `pip` as for Debian, Ubuntu, Linux & Mac applies.

You'll also need to download zip file for FFmpeg from https://ffmpeg.zeranoe.com/builds/.
Extract it and then place all the .exe files in a directory included in your PATH variable.
`C:\Windows\System32\` usually works fine.

**NOTE:** In case placing `ffmpeg.exe` in `System32` directory doesn't work, then you need to
manually add the FFmpeg directory to PATH. See this on how to do that:
https://docs.alfresco.com/4.2/tasks/fot-addpath.html or https://www.youtube.com/watch?v=qjtmgCb8NcE.

## Docker Image
[![Docker automated build](https://img.shields.io/docker/automated/jrottenberg/ffmpeg.svg)](https://hub.docker.com/r/ritiek/spotify-downloader)
[![Docker pulls](https://img.shields.io/docker/pulls/ritiek/spotify-downloader.svg)](https://hub.docker.com/r/ritiek/spotify-downloader)

We also provide the latest docker image on [DockerHub](https://hub.docker.com/r/ritiek/spotify-downloader/).

- Pull (or update) the image with `docker pull ritiek/spotify-downloader`.

- Run it with `docker run --rm -it -v $(pwd):/music ritiek/spotify-downloader <arguments>`.

- The container will download music and write tracks in your current working directory.

Changing the root directory where the tracks get downloaded to any different than the current
directory tree with `-f` argument will NOT work with Docker containers.

**Example - Downloading a Playlist**

```
$ docker run --rm -it -v $(pwd):/music ritiek/spotify-downloader -p https://open.spotify.com/user/nocopyrightsounds/playlist/7sZbq8QGyMnhKPcLJvCUFD
$ docker run --rm -it -v $(pwd):/music ritiek/spotify-downloader -l ncs-releases.txt
```

## Vagrant Box

[@csimpi](https://github.com/csimpi) has posted very detailed instructions
[here](https://github.com/ritiek/spotify-downloader/issues/293#issuecomment-400155222).
Quoting them so they don't get lost:

> ## Installing Virtualbox and Vagrant
> You will need Vagrant from http://vagrantup.com, and virtualbox from https://www.virtualbox.org/.
>
> ## Setting up Vagrant virtual machine
> Make an empty folder, this folder will contain your vagrant machine.
> Step into the folder and run the following commands:
> ```
> vagrant init ubuntu/trusty64
> vagrant up
> ```
> Log in to the installed linux instance **(password: vagrant)**
> ```
> vagrant ssh
> ```
> Run the following commands:
> ```
> sudo apt-get update
> sudo apt-get -y upgrade
> sudo apt-get install -y python3-pip
> sudo apt-get install build-essential libssl-dev libffi-dev python-dev
> sudo apt-get install git
>
> cd ~
> git clone https://github.com/ritiek/spotify-downloader
> cd spotify-downloader
> pip3 install -U -r requirements.txt
> sudo apt-get install ffmpeg
> ```
>
> You will get a ready-to-use environment and installed version of the awesome `ritiek/spotify-downloader` library.
>
> You can link your inside download folder to your physical hard drive, so you will be able to get your downloaded files directly from your main operation system, don't need to be logged in to the Vagrant virtual machine, your downloaded files will be there on your computer, and the library won't make any footprint in your system. That's cool, isn't it?
