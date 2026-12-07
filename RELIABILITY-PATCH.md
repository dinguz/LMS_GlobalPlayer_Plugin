# Global Player (UK) reliability patch 2.7.6.10

Unofficial patch on top of plugin version 2.7.6. It is being offered upstream as
separate pull requests; until those are merged (or if they are not), this branch
holds the complete patched plugin.

What it does:

- retries the programme and track web sockets, segments and the master playlist
  with back-off instead of ending the stream after a short network or CDN hiccup
- fixes playlist position handling around programme changes (404s on `#EXTINF`
  lines just after the hour, skips or repeats when switching playlists)
- starts live after a power cycle, reconnect, resume after pause or failed
  rebuffer, instead of minutes behind live; continues seamlessly at a programme
  change
- shows title, artist and artwork when the matching audio plays, not 45-50 s early
- logs one line per stream start (why, how, how far behind live)

## Install

Either replace the three files in your installed plugin folder
(`.../InstalledPlugins/Plugins/GlobalPlayerUK/`) with the ones in `GlobalPlayerUK/`
on this branch, or apply the diff to an unmodified 2.7.6:

```
cd <path>/InstalledPlugins/Plugins/GlobalPlayerUK
patch -p2 --dry-run < globalplayer-reliability.patch && patch -p2 < globalplayer-reliability.patch
```

Then restart LMS. A plugin update through LMS overwrites the patch.
