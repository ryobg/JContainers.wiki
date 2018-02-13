#### API overview

JC API declared by the following scripts:

- Instanceable containers, an objects - `JArray`, `JMap`, `JFormMap`, `JIntMap`. `Instanceable` means you can create multiple instances of arrays, maps, form-maps (the same way like you can have multiple arrays, strings in Papyrus)
- `JValue` - in OOP world we'd say that `JArray`, `JMap`, `JFormMap`, `JIntMap` are inheriting `JValue` functionality.
- Global containers - `JDB`, `JFormDB`. Unlike instanceable containers, there is only one instance of JDB, JFormDB, and you don't have to create them
- Utility, JC installation validation - `JContainers`

#### Instanceable containers

To use any instanceable object, you must first create (instantiate) it with the `object` function or retrieve it from somewhere:

```lua
int array = JArray.object()
int map = JMap.object()
int anotherArray = JDB.solveObj(".myArray")
```
Any function that returns an object actually returns its **identifier**. An identifier is a unique number that ranges from -2^31 to 2^31. Zero identifier points to a non-existing object. Each container is distinguished by this identifier. It's almost the only way to interact with a container. 

Once created, you may put data in the array, the map:
```lua
JArray.addStr(array, "it’s me")
JArray.addForm(array, GetTargetActor())
JMap.setInt(map, "health", GetTargetActor().getAV("health"))
```
And read the data back:        
```lua
string text = JArray.getStr(array, 0)
form actor = JArray.getForm(array, 1)
int health = JMap.getInt(map, "health")
```

#### JArray

Ordered collection (array) of values. It is dynamically resizeable, and can store any number of values of any combination of types.

#### JMap, JFormMap and JIntMap

All of them are **associative** containers (sets of unique keys and values where each key associated with one **value**). Each key must be unique within a given container. In a JMap, a key is a string, while a JFormMap key is a form (a form is any actor, item, quest, spell - almost everything in Skyrim). In a JIntMap key is, obviously, an integer value.

```lua
int map = JMap.object()
JMap.setForm(map, "me", GetTargetActor())
form actor = JMap.getForm(map, "me")
```

#### JValue

An interface that shows what functionality JArray, JMap and JFormMap share. So each of them can be emptied, serialized and deserialized to/from JSON and more.

```lua
int array = JArray.object()
int map = JMap.object()
-- equivalent ways to do same things.
-- all count functions return zero as new containers are empty
JValue.count(array) == JArray.count(array) == JValue.count(map)
-- write container content into file:
JValue.writeToFile(map, "map.txt")
JValue.writeToFile(array, "array.txt")
```

#### JDB

Take it as a global entry point - you put information in it under a string key "yourKey", and then you can access to it from any script in the game. There is only one JDB in game, so each time you access it you access that one, single JDB. It is an **associative** container like JMap (it is, in fact, JMap internally), but the script interface is slightly different.

Typical JDB usage would involve:

- Put a data into JDB using following JDB functions: `setObj`, `solve*Setter` functions
- Read the data back using `solve*Getter` functions

Example of a JDB filled by its users:

```json
{
  "vMYC": {
    "characterCount": 11,
    "some-array": []
  },
  "SWPR": [],
}
```

> **Important**
>
> Choose `root key` name carefully to avoid clashes with rest of JDB and JFormDB root keys , used by another mod authors.

Examples:

```lua
 JDB.solveIntSetter(".vMYC.characterCount", 11, true)
 int count = JDB.solveInt(".vMYC.characterCount")
```

```lua
 int property potionsArray
   int function get()
     return JDB.solveObj(".SWPR.deadlyPotions")
   endfunction
   function set(int object)
    JDB.solveObjSetter(".SWPR.deadlyPotions", object, true)
   endfunction
 endproperty
```

#### JFormDB

Provides a convenient way to associate values with a form. You may find it looking like a mix of JMap and JDB - like JDB, there is only one JFormDB in game, and it's associative container, like JMap. Also it supports path resolving.
To store or retrieve value form-key and string path must be passed:

```lua
-- store...
form me = GetTargetActor()
JFormDB.setFlt(me, ".yourModFormStorage.valueKey", 10)
JFormDB.setStr(me, ".yourModFormStorage.anotherValueKey", "name")
-- and retrieve values
float value = JFormDB.getFlt(me, ".yourModFormStorage.valueKey")
```

String path must always consist of two parts: `formStorageName` and `valueKey`

`valueKey` is a key used to retrieve value or create {valueKey, value} association for a form.

`formStorageName` is a JFormMap containing {formKey, {valueKey, value}} associations.
It was added to avoid possible collisions: one mod may occasionally override value written by another mod if I'd allowed simple paths without storage name part. The fact that it is a separate storage makes it possible to access that storage, delete it without any risk to delete another mod data:

```lua
-- Will destroy everything "yourModFormStorage" contains
JDB.setObj("formStorageName", 0)
```

How any `set*` function works internally:
Once a value gets assigned via `JFormDB.set*(formKey, ".formStorageName.valueKey", value)`, JFormDB looks for `formStorageName` in the JDB (or creates it if it isn't found) and then looks for the JMap entry associated with the form key (or it creates an entry if none is found) and then creates a {valueKey, value} pair.

Slightly more advanced usage:

```lua
-- Will destroy everything associated with 'me' form in "yourModFormStorage" storage
JFormDB.setEntry("yourModFormStorage", me, 0)
 
-- Custom entry type
JFormDB.setEntry("yourModFormStorage", me, JArray.object())
```
