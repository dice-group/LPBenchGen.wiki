In this section the algorithm for the concept generations will be explained

## positive concept generation


## negative concept generation

For a positive concept each component will be negated once.
This means if a concept is an intersection of three concepts, each concept will be negated and added to the list of negative concepts. 

### Example
positive concept: `Band and  (hasAlbum some (Album and hasAwards some Award))`

So a Band which has an Album which has an Award.

This concept will yield all of the following negative concepts:

* `not Band and  (hasAlbum some (Album and hasAwards some Award))` (f.e. a Musician who has an award winning album)
* `Band and not((hasAlbum some (Album and hasAwards some Award)))` (hence a Band which has only Albums which are not award winning)