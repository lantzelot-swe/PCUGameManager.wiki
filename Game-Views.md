There are two game views available by default: All games and Favorites. These cannot be edited or removed.

It is possible to create custom game views by pressing the “...” button to the left of the game view dropdown box. A game view has a name and two sets of filters for different game fields.

The first set includes filters that must match, the second set contains filters where at least one must match. This corresponds to AND and OR conditions for the db query that is generated for the view.

**_Example:_** To create a game view that lists all C64 games where title starts with “a” or “b” you create a filter “System contains text 64” in the “must match” set and two filters “title begins with text a” and “title begins with text b” in the "any" filter set.