# LocalCacheChecker 

Console application for make synchronization with nextAPI in format of cache for application AniLibria.Qt.
Result of run application will be created set of files in current or another directory.

## How cache look like?

Cache contains from few files with extension `.json` and also file `metadata`.
File `metadata` contains description 

## Supported environment variables

* `CACHE_PATH` - you can specify the path (absolute or relative) to the folder where you want to save the cache.

## Supported CLI parameters
* `-schedule` - synchronize schedule
* `-franchises` - synchronize franchises (links between releases)
* `-types` - synchronize types (like voicers, translators etc)
* `-releases` - synchronize with update only (required before run with parameters `-releases -fullreleases -types`) releases and video episodes+torrent+members
* `-fullreleases` - make full release synchronization from scratch (don't run it often! once in day is enought!)
* `-all` - add all the parameters described above at once