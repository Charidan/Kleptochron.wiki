CONCEPT:<br/>
There will exist in some form a record of actions taken by all entities whenever their activity changes. When attempting to look at a particular $time, we will search for that $time and find the actions for each entity immediately before and after (if any) that $time. The entity will be set to the state of the preceding event, and then updated with information from the following event if necessary (for example, if the preceding event is a beginning of walking and the following event is the end of the motion, the position will be lerped).

STORAGE MODELS:<br/>
There are different ways we could store the history.
* Dictionary<Entity, List<(Timestamp + actionstate pairs)>
* List of objects sorted by Timestamp containing entity reference and actionstate
* entities retain a list of actionstates

Dictionary seems superior because we'll need to sort through the actions segregated by entity anyways, so the memory/complexity overhead is probably worth. No obvious usecase for the collected list unless we're trying to globally scroll the timeline to next/previous event, which doesn't seem like an action the game wants to support.

In the third model the entity retains its own history. The entity would not be destroyed in the code even if its representation in the present is killed/removed. Instead, it would add itself to a global list of destroyed entities, and should the timestamp of their destruction fall behind the furthest manipulable past, then the entity will be destroyed in truth.

Object creation poses a similar problem that the entity needs to return to a state of nonexistence if we view before its creation. This could be solved with a similar list of creation timestamps, but may be more easily expressed by creating a dummy event at T=0 with a disabled entity state, and existing temporal resolution will recognize the entity as being not there.

CAUSALITY:
When in the past, the entity will need a replay mode separate from its AI mode which waits for its next timestamp and then begins performing that action.

A system will need to exist for when the player interacts with an entity at a time when the entity has future timestamps in its history. A simple solution is to simply erase the entire future of an altered entity and make it behave by AI instead of replay.

Events may need to list a cause in case of causal chains. A door might have a historical event of having been opened, but the corresponding pressure plate may no longer have been touched. A system will need to exist that can detect these changes and either elide that event from the entity's history or wipe their future and return them to AI mode.