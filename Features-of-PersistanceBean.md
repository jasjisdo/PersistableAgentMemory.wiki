# Actions

This is a overview of agent actions which the agent persistance bean will provide.

The scope of this methods is AGENT

* MEMORY_SAVE
* MEMORY_MERGE?
* MEMORY_RESTORE
* MEMORY_RESTORE_MERGE?
* MEMORY_FIND
* IFACT_SAVE
* IFACT_MERGE
* IFACT_FIND
* IFACT_REMOVE

***

## MEMORY_SAVE

Complete save of the current agent memory (with all containing ifacts) in the
persistence unit.

## MEMORY_MERGE?

Merge the current agent memory with a saved agent memory

## MEMORY_RESTORE

Restore a saved agent memory. Current agent memory will be deleted.

## MEMORY_RESTORE_MERGE?

Restore a saved agent memory and merge this with current agent memory.

## MEMORY_FIND

Get a agent memory by id from persistence unit.

## IFACT_SAVE

Add a ifact to a saved agent memory.

## IFACT_MERGE

Merge a ifact with existing ifact of a saved agent memory.

## IFACT_FIND

Find a ifact of saved agent memory by id.

## IFACT_REMOVE

Remove a existing ifact from a saved agent memory.
