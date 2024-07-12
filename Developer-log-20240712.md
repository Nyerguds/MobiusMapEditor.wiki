# Progress update: 2024/07/12

### Bug fixes

* Fixed a bug in TD mode where disabling the "prebuilt" status in the building tool window's placement template would cause errors when switching to units or infantry mode because the House was set to "None".
* Fixed the fact the hash graphic used on the Map tool preview was a generated image in classic mode, instead of the "trans.icn" sprite. The difference in smoothness looked weird on the classic graphics.
* Added placement collision checks on map load of units/buildings/etc with solid overlay like walls and fields, since they bug out when they exist on the same spots in the editor.
* Fixed RA missions not applying the rule tweaks before populating the map, which means buildings which had their bibs removed in the rules could still cause buildings to disappear due to overlap with their bibs.
* The system to draw smaller flags on top of each other when putting multiple multiplayer starting points on the same point now also works for the football areas in Sole Survivor.

### Upgrades

* Reduced the padding for Templates in the Map tiles dialog, so three are visible on each row.
* The connection of the editor with Steam is now only activated when opening the Publish dialog, making it possible to leave the editor open while testing maps in-game.
* Vastly upgraded map terrain type hash-indicators, with a configurable colour per type, and terrain types shown in the placement preview on the map when holding [Shift].
* In addition to the map terrain type indicators, unit/building/terrain occupancy indicators are now added as separate option, accessible with the [F4] key,

### WIP fixes/upgrades

* Finished the filename lists for mix archive contents for all three games.
* Added more classic font support, for waypoints and building rebuild priority indicators.
* Added mix content detection for bitmap files, since RA v3.03 uses those in its WOL user interface files in wolapi.mix.
* Fixed bugs in the new overlap indicators system that made it not correctly analyse the overlap of objects that potentially have parts sticking out on neighbouring cells (such as trees and buildings).
* Fixed the overlap outline indicator for Nod units not showing in the Nod unit colour, due to me unifying all overlap painting into a single function.
* Converted more of the file identification code to use a `Stream` rather than a byte array. This speeds up the detection process of mix archive contents, since the system does not need to read the entire file into memory to identify it.
* Fixed a bug in Dune II SHP file loading. This didn't affect the actual shp files used in the editor (the C&C mouse cursor shp files use this type, and the editor's classic mode uses some images from that), but did interfere with its detection in mix archives.

### What's left

So yea, lots of stuff got done. The mix file browsing feature is completely finished, and I'm very close to finishing the entire classic font support. I expect the new version to be released in a few weeks.

The only remaining details are:

* Speeding up more of the file type detections inside the .mix archives by making them use a `Stream` instead of reading the entire file into memory. This will sadly never work for ini files though since they need to be fully analysed to see if they're valid. So to get around that, the trick is mostly to have identifying code using a `Stream` for absolutely all other formats in the .mix archives, so larger files can be identified in advance and excluded from any checks that looks for ini files. This is already the case for the biggest offenders, namely VQA videos and AUD audio files, but a few types still remain.
* Finishing classic fonts support. Still todo are "FAKE" labels for RA buildings, and techno (unit / building / terrain) triggers. Since techno triggers will use an absolutely tiny 3-point font, which is quite hard to read, I'm considering only enabling the classic fonts in the image export function by default, since classic 24-pixel-per-cell image exports currently blur the techno triggers to be completely unreadable, and the 3-point font will still be a lot better than that.
* Writing a system to allow opening TD (and possibly Sole Survivor) .bin terrain maps which don't have an accompanying .ini file. This shouldn't be too hard to achieve in terms of the actual loading, but it's a bit tricky to get the internal communication right that indicates which file type was loaded.
