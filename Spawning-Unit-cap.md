Upon building the level, the builder script will instantiate a predefined number of units as children of their respective “pools”. A spawned unit, will have its position updated to that of its spawn location, given its script references,
and finally enabled. On death, these units will be disabled and returned to their pool transform.

This is done to avoid Instantiate/Destroy cycles and reduce garbage collection.