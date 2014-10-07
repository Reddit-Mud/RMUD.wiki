### Rooms

Rooms are one of the basic [[MudObjects|Building Guide : MudObject]] that make up the game world. Almost everything in the game world is either a [[thing|Building Guide : Thing]] or a room. All rooms have some basic properties.

* `String Short` - The name of the room that is displayed at the beginning of the locale description.
* `DescriptiveText Long` - The long description of the room.
* `RoomType RoomType` - Either `RoomType.Exterior` or `RoomType.Interior`. Exterior rooms are lit by the sun. Interior rooms are dark by default.

Rooms have contents. Use `Thing.Move` to put things in the room.

Rooms can have [[scenery|Building Guide : Scenery]]. Scenery is a kind of thing that isn't interactive, but provides further details for the room description. Add scenery using  
* `void AddScenery(Scenery SceneryObject)`
* `Scenery AddScenery(String Description, params String[] Nouns)` - Creates and returns a new scenery object.

Rooms have [[links|Building Guide : Links]], or exits, to other rooms. Add a link using
* `void OpenLink(Direction Direction, String Destination, (optional) MudObject Door)`

Opening a link does not open a link back from the other room.

### See Also:
[[Building Guide : Links]]  
[[Building Guide : Scenery]]  
[[Building Guide : Thing]]  
