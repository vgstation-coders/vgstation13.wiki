This page is related to https://github.com/d3athrow/vgstation13/pull/5464 , and is mostly useless until it gets merged.

-----

# All the new things

First, let's go through two new objects which have been added
* Docking port

There are two types of docking ports - shuttle and destination. Shuttle docking ports are installed on shuttles, and are very essential - without them, shuttles won't be able to move at all. Destination docking ports are mostly placed in space, and act as beacons for shuttles to move to. They can be placed on shuttles, too - this allows two shuttles to dock and move together.
* Shuttle control console

This very important computer allows ordinary, mortal beings to control shuttles. It can be built and connected to any shuttle with can_link_to_computer set to either LINK_FREE (0) or LINK_PASSWORD_ONLY (1). Mining and research shuttles start with LINK_FREE, the salvage shuttle starts with LINK_PASSWORD_ONLY (and the password is written on a paper somewhere in the ship).  
Adminghosts can link these computers to ANY shuttle using a special option below - including the emergency shuttle (it's impossible to trigger round end by moving it, so don't worry).  
Once the shuttle is linked, it can be sent to any docking port in its memory. Adminghosts, however, can use a special option below to allow the computer to send the shuttle to ANY docking port in the world. 

# How to create a new shuttle (for coders/mappers)

(*It's assumed that you know the basics of Dream Maker*)

The new datum-based shuttle system makes creating new shuttles very easy.
Take a look at the mining shuttle (code/game/shuttles/mining.dm):
    
    /datum/shuttle/mining
    	name = "mining shuttle"
    	can_link_to_computer = LINK_FREE
    	req_access = list(access_mining)
    
    /datum/shuttle/mining/initialize()
    	.=..()
    	add_dock(/obj/structure/docking_port/destination/mining/station)
    	add_dock(/obj/structure/docking_port/destination/mining/outpost)
    
    /obj/machinery/computer/shuttle_control/mining/New()
    	link_to(mining_shuttle)
    	.=..()
    
    /obj/structure/docking_port/destination/mining/station
    	areaname = "cargo bay"
    
    /obj/structure/docking_port/destination/mining/outpost
    	areaname = "mining outpost"

Let's start with the /datum/shuttle/mining part
* **name** - this is, quite obviously, the shuttle's name. It's shown on the linked shuttle control consoles and in some admin commands which require you to choose a shuttle.
* **can_link_to_computer** can have three values - LINK_FREE (same as 0), LINK_PASSWORD_ONLY (same as 1) and LINK_FORBIDDEN (same as 2). The variable's function is explained above. If you set it to LINK_PASSWORD_ONLY, please make the password obtainable somehow!
* **req_access** list is passed to shuttle control consoles on link_to. If the shuttle is public, leave it at either list() or null. Otherwise, travel through the code and find the access which suits the shuttle the best.

But there's more! The following variables can be played around with to create the perfect shuttle for you:
* **use_transit** - NO_TRANSIT (0), TRANSIT_ACROSS_Z_LEVELS (1), TRANSIT_ALWAYS (2) - pretty self-explanatory. Useless if you don't define a transit docking port (more about it later)
* **pre_flight_delay** - This is how long the shuttle waits before going into transit. If there's no transit port defined, after this delay the shuttle will arrive at the destination.
* **transit_delay** - This is the time the shuttle spends in transit before arriving at the destination. Useless if you don't define a transit port.
* **cant_leave_zlevel** - a list of all types which are forbidden from leaving the current zlevel on a shuttle. The types are associated with the error message which is displayed when you attempt to move the shuttle. The default is: list( /obj/item/weapon/disk/nuclear = "The nuclear authentication disk can't be transported on a shuttle." ), and it's wise not to change it
* **cooldown** - This is the time the shuttle must wait before moving again, after successfully traveling somewhere.
* **stable** - If 0, mobs that aren't buckled will be stunned when the shuttle moves. Items may also be thrown back.
* **innacuracy** - It's best to leave it at 0. The shuttle's final location after moving will be offset by rand(-innacuracy,innacuracy).
* **collision_type** - COLLISION_DESTROY (0) or COLLISION_DISPLACE (1). This determines what happens to mobs and other things with which the shuttle collides. At 0, they will be destroyed and gibbed. At 1, they will be displaced. All shuttles are 0 by default, other than taxis - which are designed for extensive public use, and having them gib people would be silly.

-------------

The initialize() proc is essential unless you don't want your shuttle to be able to travel anywhere without an admin's help
* **.=..()** must always be included at the beginning!
* **add_dock()** proc finds a docking port of the specified type (example: *add_dock(/obj/structure/docking_port/destination/mining/station)*) and adds it to the shuttle's memory. Be sure that the docking port of that type is placed on the map!
* **set_transit_dock()** proc is the same as above, but instead of adding the docking port to the shuttle's memory it sets it as the shuttle's transit port. This means that the shuttle will fly to it after departing, spend some time there and finally arrive at the destination.

-------------

Same goes for destination docking ports - if you don't want your shuttle to be able to travel right away, you can skip their definition.
* **areaname** variable is pretty much the only variable that you'll want to change - the text there is displayed on shuttle control consoles as the name of the destination.

-------------------------
Now create a file in code/game/shuttles/ with your subtype of /datum/shuttle.
Once you have everything done and ready, slap something like:
    
    var/global/datum/shuttle/my_shuttle_type/awesome_shuttle = new(starting_area = /area/shuttle/my_shuttle/start)
    
somewhere, preferably at the beginning of the file with your shuttle, to keep everything consistent. If your shuttle is only going to be featured in one map, it would be better to put that line on the beginning of the map's .dm file (like /maps/tgstation.dm).

If you want to have a shuttle control console linked to your shuttle automatically, create a subtype of /obj/machinery/computer/shuttle_control with
    
    link_to(awesome_shuttle)
    ..()
    
in the New() proc (like in the code snippet above)

---------------------
For an example of a bit more interesting shuttle, see code/game/shuttles/vox.dm. It's coded so that once it returns to its starting location, the round ends.

# How to create a new shuttle (for admins)

NOTE: If you want a shuttle to be able to move to a docking port without problems, make sure the shuttle's docking port and the destination docking port are facing opposite directions! (NORTH and SOUTH, for example)

New shuttles can be created during the round by admins, and it's very easy!

1. Create flooring and walls using the **spawn** command
2. Either use the station's blueprints (might be kinda wonky around the corners) OR spawn an admin-only item called beacon based area designator (/obj/item/weapon/beacon_dispenser) and use it to create the area
3. Hit the 'Shuttle Magic' command in the 'Fun' tab, create a shuttle docking port and hit **Turn current area into a shuttle**.

NOTE: If you want other shuttles to be able to dock to your shuttle, spawn the destination docking ports BEFORE completing the third step!

Other commands in the 'Shuttle Magic' window can be used to get your shuttle to move to anywhere you want!