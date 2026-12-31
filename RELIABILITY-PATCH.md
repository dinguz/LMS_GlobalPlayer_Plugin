# Global Player (UK) reliability patch 2.7.6.23

Unofficial patch on top of plugin version 2.7.6. It is being offered upstream as
separate pull requests; until those are merged (or if they are not), this branch
holds the complete patched plugin.

What it does:

- retries the programme and track web sockets, segments and the master playlist
  with back-off instead of ending the stream after a short network or CDN hiccup; every
  request has its own time limit, so a stream recovers soon after an internet outage
- finds the position in the programme playlist by segment time, never by line
  number: no 404s on `#EXTINF` lines just after the hour, no skips or repeats when
  switching playlists, and no stalls in programmes longer than about 4 hours (where
  Global's playlist becomes a sliding window)
- does not play about 10 seconds twice when Global's segment times step back, or when a
  new playlist comes from another server at Global with slightly different times
- gives every player its own listening session at Global, so two players on the same
  station no longer disturb each other around a programme change
- ends a programme by time; continues seamlessly with the next programme
- starts live after a power cycle, reconnect or failed rebuffer, instead of minutes
  behind live; after a pause it resumes where it was while the programme lasts, and
  goes back to live at the next programme change
- shows title, artist and artwork when the matching audio plays (within a few
  seconds), using the track information Global embeds in the audio segments
- connects the web sockets without blocking LMS (no more waiting on DNS, TCP or TLS
  in the LMS main loop, no polling every second)
- ignores unreadable answers from Global instead of breaking a stream or a menu
- logs one line per stream start (why, how, how far behind live)

## Install

Either replace the five files in your installed plugin folder
(`.../InstalledPlugins/Plugins/GlobalPlayerUK/`) with the ones in `GlobalPlayerUK/`
on this branch, or apply the diff to an unmodified 2.7.6:

```
cd <path>/InstalledPlugins/Plugins/GlobalPlayerUK
patch -p2 --dry-run < globalplayer-reliability.patch && patch -p2 < globalplayer-reliability.patch
```

Then restart LMS; the plugin settings page should show version 2.7.6.23. A plugin update
through LMS overwrites the patch.
