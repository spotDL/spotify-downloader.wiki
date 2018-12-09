## Exit Codes

- `0` - Success
- `1` - Unknown error
- `2` - Command line error (e.g. invalid args)
- `3` - `KeyboardInterrupt`
- `10` - Invalid playlist URL
- `11` - Playlist not found

These exit codes may change in the future and were created to make integration in other applications possible, i.e. the GUI for this command line tool, [spotifube](https://github.com/linusg/spotifube).
