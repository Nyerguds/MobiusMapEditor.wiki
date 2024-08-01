# Progress update: 2024/06/11

So, this weekend, I was planning to finish development on the "open from .mix archive" feature, when someone reported an extremely bizarre bug related to RA triggers. They got a message saying the trigger House was illegal value "0", and would be replaced by "None".

This was bizarre for two reasons: first of all, value 0 isn't illegal, it's simply the first House on the list. And secondly, the invalid value turned out to be -1, which _is_ "None". So not only was the error reporting the wrong value from the trigger (the loop / persistence status, as it turned out), but it was saying the trigger house was illegal value "None", and fixing it by putting it to exactly that same value.

The error and parsing itself were easily fixed, of course. However, that led me to test if "None" was actually ever a legal value for RA triggers, and, boy howdy, that was quite a rabbit hole. I ended up testing every single Event, and trying out whether having it without a trigger House crashed the game.

For a lot of events, like "# of units destroyed", it makes sense, since the argument of the Event needs a number, so the House that needs to be checked is the trigger House. Another class of events, like "No Factories Left" and "Civilians Evacuated", need a House, but don't get an argument, and act more like TD-style Events in that aspect, using the House set on the trigger. Okay, kind of annoying to have a few not conforming to RA's new structure, but still manageable.

But others, like "House Discovered", "Units Destroyed", and "All Destroyed", all take a House as actual Event argument, meaning they should not need anything else, and yet they crash when no House is set on the trigger itself, which makes no sense at all.

So yea, I ended up adding an extra check in the RA triggers checking to warn about these if no House is filled in.

Some other oddities also showed up in this testing:
* A "Leaves Map" event, without the House set, simply triggers immediately from the start of the mission
* The "Thieved By" event doesn't work correctly, and never fires at all.
* The "All Fakes Destroyed" event doesn't work correctly, and always fires immediately on mission start.

Oh, and, during my testing, I noticed the "Build Aircraft" trigger never worked, while the ones for buildings, units and infantry worked fine. However, some deeper investigation made me realise that the error in was _in the editor,_ not in the game... which led me down yet _another_ rabbit hole:

For some bizarre reason, the developers chose to make land vehicles, aircraft and boats all objects of the same "UnitType" internally. This caused issues because they you have duplicate IDs, so they decided to just add a large value (32 for aircraft, 64 for boats) to the IDs of these objects. This all works okay in the editor, but it does mean that in the "Build Aircraft" Event, the data saved in it was this mangled ID, and not the real ID value expected by the game.

So, to get rid of that mess, I now actually made a `VehicleType`, `AircraftType` and `VesselType` to easily distinguish them. All of these are sub-classes of the original `UnitType`, which means none of this causes real behaviour changes, but now they're much easier to distinguish without any mess in the IDs.