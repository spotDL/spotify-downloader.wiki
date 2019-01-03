Welcome to the spotify-downloader wiki!

If you haven't already, go check out the [README](https://github.com/ritiek/spotify-downloader/blob/master/README.md) to get a basic overview for what this tool is about. More advanced topics and use-cases will be covered on various wiki pages.

Start by choosing a topic you wish to learn more about from the sidebar.

**spotify-downloader typically follows the below process to download a Spotify track:**

- Get the artist and track name of the track from Spotify

- Search for this track on YouTube

- Downloads the audiostream from YouTube in an `.m4a` or `.webm` format (as specified)

- Locally encode this audiostream to `.mp3` format or as mentioned in `--output-extension` using FFmpeg.

- Finally read and add metadata from Spotify to this encoded track