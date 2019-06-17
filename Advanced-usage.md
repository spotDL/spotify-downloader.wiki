## Config file

At first run, this tool will generate a `config.yml` and mention the location
where it gets placed to. You can then modify this `config.yml`
to override any default options.

This `config.yml` will ideally be written to:

* For Linux: `~/.config/spotdl/config.yml`
* For Windows: `C:\Users\<user>\AppData\Local\spotdl\config.yml`. 
* For macOS: `~/Library/Application Support/spotdl/config.yml`

Also note that config options are overridden by command-line arguments.

If you want to use custom `.yml` configuration instead of the default one, you can use `-c`/`--config` option, e.g. `spotdl -s "adele hello" -c "/home/user/customConfig.yml"`

## Set custom YouTube search query

If you're not matching with correct tracks on YouTube, you can tweak the search
query (`search-format`) in `config.yml` according to your needs. Currently the
default search query is set to `'{artist} - {track_name} lyrics'`. You can specify
other special tag attributes in curly braces too. The following tag attributes are
supported:

* `track_name`
* `artist`
* `album`
* `album_artist`
* `genre`
* `disc_number`
* `duration`
* `year`
* `original_date`
* `track_number`
* `total_tracks`
* `isrc`

## Set custom filenames

You can also set custom filenames for downloaded tracks in your `config.yml` under
`file-format` key. By default, downloaded tracks are renamed to `'{artist} - {track_name}'`.
You can also create sub-directories with this option. Such as setting the `file-format` key to
`'{artist}/{track_name}'` will create a directory with the artist's name and download the matched
track to this directory.

This option supports same tag attributes as in [setting custom YouTube search queries](https://github.com/ritiek/spotify-downloader/wiki/Advanced-usage#set-custom-youtube-search-query).

## Set YouTube API key

By default this tool will scrape YouTube to fetch for matching video tracks.
However, you can optionally use YouTube API for faster response time.
To do this, [generate your API key](https://developers.google.com/youtube/registering_an_application)
and then set it in your `config.yml`.

## Maintaining a skip tracks file

You can keep a skip file to prevent the tracks present in skip from being downloaded again.
This is faster than having the tool automatically check (which may sometimes also result in poor detection)
whether a previous track with same filename has been already downloaded.

This skip file can be then passed to `--skip` parameter when downloading using `--list` parameter
which will skip all the tracks mentioned in the skip file.

This maybe be useful with `--write-successful` parameter which writes the successfully
downloaded tracks to the filename passed. 

`--skip` and `--write-successful` parameters may also point to the same file.

For more info; see the relevant issue
[#296](https://github.com/ritiek/spotify-downloader/issues/296) and PR [#386](https://github.com/ritiek/spotify-downloader/pull/386).

## Use a proxy server

To use a proxy server you can set the `http_proxy` and `https_proxy` environment variables, for example:

```console
$ env http_proxy=http://127.0.0.1:1080 spotdl ...
```

For a detailed explanation see [#505 (comment)](https://github.com/ritiek/spotify-downloader/issues/505#issuecomment-487456328).