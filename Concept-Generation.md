In this section the algorithm for the concept generations will be explained

## positive concept generation


## negative concept generation

For a positive concept each component will be negated once.
This means if a concept is an intersection of three concepts, each concept will be negated and added to the list of negative concepts. 
Furthermore if the concept is itself a complex expression (so not a class) it will go through all of these sub expressions and add a negation of these to the negative concepts. 

### Example
positive concept: `Band and  (hasAlbum some (Album and hasAwards some Award))`

This concept will yield all of the following negative concepts:

* `not Band and  (hasAlbum some (Album and hasAwards some Award))`
* `Band and not((hasAlbum some (Album and hasAwards some Award)))`
* `Band and (hasAlbum some not((Album and hasAwards some Award)))`
* `Band and (hasAlbum some (not Album and (hasAwards some Award))`
* `Band and (hasAlbum some ( Album and not((hasAwards some Award)))`