# What is a construction datum?

A construction datum (/datum/construction) is a code object intended to act as a handler for moving through steps in a process which requires features such as state changes, icon updates, do_afters, busy checks, multiple useable items, storage of used items, stack and welder checks, and so on.

The construction datum has a holder atom to which the construction is being applied, a step list which it goes through to progress construction, and many many many many procs.

# How do I use one?

Usage of construction datums depends on what you're trying to do with them.
There are several kinds of uses for construction datums:
 - Checking and tracking items attached to a frame in any order - e.g. mech chassis construction
 - Creating a required list of actions to produce a resultant atom
 - Moving backwards and forwards through a several-stage set of actions - e.g. mech construction

## Using the datums

When you create a construction datum, you want to hook it into your atom's code. This is typically done using attackby(), but you can use it pretty much anywhere. The important proc for the datum is action(). Its args are the atom you want to check, and the user.

### The right kind of datum

Depending on action() and type, the datums work in different ways. If you want a take-any datum i.e. one that accepts any of the steps to be done in any order, use check_all_steps(used_atom, user) in action(). If you want to have a one-way progress, use a datum with check_step(used_atom, user). If you want to have a reversible step list, use a /datum/construction/reversible, and check_step(used_atom, user) in action().

## Adding a step

A new plain construction datum has no steps. Depending on if the datum is reversible or not, the steps can look pretty different, but the basics are

    list( Co_KEY = /path/to/item,
        Co_DESC = "Its GUI has been written in Visual Basic.",
        Co_AMOUNT = 1,
        Co_DELAY = 30,
        Co_START_MSG = "{USER} begin{s} to fandangle {HOLDER}",
        Co_VIS_MSG = "{USER} fandangle{s} {HOLDER}")

Let's break this down a little
 - Co_KEY
   - The type of item to use for the step. This can also be a list of valid types, but a plain type is accepted as well.
 - Co_DESC
   - What the holder atom's description is set to when this step is reached.
 - Co_AMOUNT
   - How much we take from the used atom. What this does is largely contextual, but it uses welding fuel from welders, takes from stacks, and takes the according number of items.
 - Co_DELAY
   - Pretty self-explanatory, the delay of the do_after that the user experiences trying to complete this step.
 - Co_START_MSG
   - The message put out when the user begins a step with a delay.
 - Co_VIS_MSG
   - The message put out when a step is completed.