# What is an event?
Let's start this off with an example. Say you had a machine that tracked a mob's movement; how would you go about this? In the past it was common for oldcoders to hardcode this into the mob's movement functions like this:

``` DM
/mob/Move()
	...

	special_machine.mob_moved()
```

This is terrible. It fragments the code, makes maintaining the code harder, etc...

An event is an action on an object that anybody can listen to, and be notified when said object does this action.
With our movement tracking machine example the machine could listen to the `on_moved` event on the mob in question.
When this even triggers it can do whatever it needs to do.

# That sounds great! How do I use them?
Events are datums on the owning atom, their variable names begin with `on_`. A full list of events will be made soon™.

## Listening to events.

To register to be notified of an event, you call the `Add()` proc on the corresponding event datum. For example:

``` DM
on_moved_key = my_mob.on_moved.Add(src, "mob_moved")
```

`Add()` takes 2 arguments:
* The object that is listening.
* The proc to be called when the event triggers.

It returns a 'key' that can be used in the `event.Remove()` proc to stop listening. This key system will likely be deprecated in the future.

To stop listening, you call `Remove()` on the event datum in question, passing it the key from `Add()` as argument:

``` DM
my_mob.on_moved.Remove(on_moved_key)
```

The proc name passed as the second argument to `Add()` will be called with 1 argument: A list of arguments passed from the event's invocation.
The contents of this list are different on an event-to-event basis.

## The specific event I want doesn't exist!
Fear not! Adding events is not frowned upon and incredibly simple!

### Creating an event
To add an event, first you'll have to define a variable for it:

``` DM
/obj/machinery
	var/event/on_power_change
```

Then you have to create and delete the event in question in `New()` and `Destroy()` respectively:

``` DM
/obj/machinery/New()
	. = ..()
	on_power_change = new(owner = src)

/obj/machinery/Destroy()
	. = ..()
	qdel(on_power_change)
	on_power_change = null
```

**Notes:**
* Due to N3X15 not understanding DM, the owner must be set via `owner = src` in `new`'s arguments, this is also something that will be deprecated in the future.
* You should always create the event in `New()`, do not create it at the variable definition level (`var/.../myvar = new`) as this will break when pooling gets involved.


### Invoking an event
So now you have your shiny event ready for action, how do you trigger it? It's simple: just use `INVOKE_EVENT`!

`INVOKE_EVENT` is a simple macro to handle triggering the event, it takes 2 arguments:
* The event to invoke.
* The list of arguments to be passed down to any potential listeners.

For example: The `on_moved` event gets invoked in `atom/movable/Move()`.