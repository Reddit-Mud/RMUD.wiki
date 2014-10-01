### Things

Things are one of the basic [[MudObjects|Building Guide - MudObject]] that make up the game world. Almost everything in the game world is either a thing or a [[room|Building Guide - Room]]. All things have some basic properties.

* String Short - The name of the object, for example 'red apple'.
* DescriptiveText Long - The description, for example "There is a single bite missing from this otherwise shiny red apple."
* String Article - Either "a" or "an", change this property as appropriate for object's whose short begins with a vowel.
* String Indefinite - A property to get the indefinite. By default, it is Article + Short, as in 'a red apple'.
* String Definite - A property to get the definite. By default, it is "the" + Short, as in 'the red apple'.
* NounList Nouns - The list of words used for matching this object. For example, "red", "apple".
* MudObject Location - The room, player, or other container this object is currently inside.

Things can implement [[rules|Building Guide - Rules]] to govern how they behave. For example, [[actors|Building Guide - Actor]] implement [[TakeRules|Building Guide - Take]] to prevent them being taken.

You don't need to create a new subclass for most basic things. The constructor `Thing(String Short, String Long)` will create an object for you with the appropriate nouns and article.

Thing also provides the static function `public static void Move(MudObject Object, MudObject Destination, RelativeLocations Location = RelativeLocations.Default)` which is used to move things from one location to another. `Thing.Move` handles all of the book-keeping required when moving an object, and handles cases where the thing is not currently anywhere. It should be the only method used for moving things.

