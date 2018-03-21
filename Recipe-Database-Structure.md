File: **replicator_recipes.db**

***

Table _**notes**_:

This contains the notes.


* `id (int)`: autoincremented id
* `title (text)`: text shown in the notes list
* `text (text)`: content of the note

***

Table _**recipes**_:

* `id (int)`: autoincremented id
* `title (text)`: the title of the recipe
* `ingredients (text)`: the ingredients of the recipe, seperated by newlines
* `text (text)`: the actual recipe text
* `thumbnail (text)`: thumbnail image for the search list, base64 data, will be changed to blob in the future
* `image (text)`:  image shown when opened recipe, base64 data, will be changed to blob in the future
* `selected (int)`: if 1 shown in the marked recipes list, default 0

