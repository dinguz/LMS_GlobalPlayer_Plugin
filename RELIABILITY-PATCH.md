# Global Player (UK) reliability patch 2.7.6.13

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
- shows title, artist and artwork when the matching audio plays (within a few seconds), using
  the track information Global embeds in the audio segments as the time reference
- logs one line per stream start (why, how, how far behind live)

## Install

Either replace the three files in your installed plugin folder
(`.../InstalledPlugins/Plugins/GlobalPlayerUK/`) with the ones in `GlobalPlayerUK/`
on this branch, or apply the diff to an unmodified 2.7.6:

```
cd <path>/InstalledPlugins/Plugins/GlobalPlayerUK
patch -p2 --dry-run < globalplayer-reliability.patch && patch -p2 < globalplayer-reliability.patch
```

Then restart LMS; the plugin settings page should show version 2.7.6.13. A plugin update
through LMS overwrites the patch.

(The branch name still says 2.7.6.10 so that existing links keep working; the content is 2.7.6.13.)
