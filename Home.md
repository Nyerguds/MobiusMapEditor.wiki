Welcome to the MobiusMapEditor wiki!

This is mostly a place where developer logs and progress reports will be put.

### Features currently planned and in development:

* Open missions straight from .mix archives. (Done, but still needs some polish)
* Scan all .mix archives in the defined classic and remastered folders, and show the ones that have mission content in the "File" menu. (Done)
* Optimise file type detection scanning of files inside mix files to all use `Stream`, to speed up the detection. (In progress)
* Add all known filenames used in TD, RA and Sole to the mix analysis system. (done)
* Split `ClassicSpriteLoader` into to different classes for all file types, with an "autodetect from stream" type function on each one. (Planned)
* Allow opening Tiberian Dawn (and possibly Sole Survivor) raw terrain maps without accompanying ini file. (Planned)
* Finish classic fonts support for map indications. (Partially done; already implemented for celltriggers, waypoints and rebuild priorities, still needs to be done techno triggers. Confirmed that the tiny 3-point font is available in C&C95, DOS C&C and RA files, so it can be used for techno triggers.)

### Development logs:

Most of the older development history can be found [in the original dev thread on the Steam forum](https://steamcommunity.com/workshop/discussions/18446744073709551615/3412056228828174003/?appid=1213210).

* [[Developer log 20240611]]
* [[Developer log 20240712]]