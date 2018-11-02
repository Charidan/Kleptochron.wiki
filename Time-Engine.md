CONCEPT:<br/>
There will exist in some form a record of actions taken by all entities whenever their activity changes. When attempting to look at a particular $time, we will search for that $time and find the actions for each entity immediately before and after (if any) that $time. The entity will be set to the state of the preceding event, and then updated with information from the following event if necessary (for example, if the preceding event is a beginning of walking and the following event is the end of the motion, the position will be lerped).

STORAGE MODELS:<br/>
There are different ways we could store the history.
* Dictionary<Entity, List<(Timestamp + actionstate pairs)>
* List of objects sorted by Timestamp containing entity reference and actionstate

Dictionary seems superior because we'll need to sort through the actions segregated by entity anyways, so the memory/complexity overhead is probably worth. No obvious usecase for the collected list unless we're trying to globally scroll the timeline to next/previous event, which doesn't seem like an action the game wants to support.