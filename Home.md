# Overview
GM Forge runs on a custom built library 'framework' know as 'sync'.

Sync works like so.

You first instance a 'sync' object, using sync.obj() or sync.dummyObj().

Almost all UI elements are registered in sync. sync.render(\[ui-name\], function(\[sync obj\], \[dom element\], \[scope object\]));


# Sync

## Helpers
### sync.render([String] Key, [Function] RenderFunction*)

Returns or registers the function saved under the 'Key' argument. 

### sync.newApp([String] UI-Name, [Object] Obj*, [Object] Scope*)


### sync.updateApp([JQuery Selector] App, [Object] Obj)

Updates a specific 'app' using the Obj value as its sync object


### sync.update([Object] ReplaceData*)

Calls the sync object to update all dom elements linked to it. This will fire any functions registered under the 'listen' field of the sync object.

## Instancing
### sync.dummyObj()

 {

   _lid,

   _uid,

   _apps[],

   listen{}, // List of "Listening" functions that execute when the object is updated or sync'd
   addApp([JQuery Object] app),

   update([Object] newData*), 

   sync(), // doesn't run a console command 

   removeApp([JQuery Object]),

   id(),

 }


### obj

{

  _lid,

  _uid,

  _apps[],

  listen{}, // List of "Listening" functions that execute when the object is updated or sync'd

  addApp([JQuery Object] app),

  update([Object] newData*), 

  sync([String] Command*), 

  removeApp([JQuery Object]),

  id(), 

}

## Value Referencing
### sync.newValue([String] Name*, [Any] Value*, [Number] min*, [Number] max*, [Object] Modifiers*)

{

  name,

  current,

  min, 

  max, 

  modifiers{},

}


### sync.modifier([Object] Reference Object, [String] ModKey, [Any] NewValue*)



### sync.removeModifier([Object] Reference Object, [String] ModKey)

### sync.clamped([Object] Reference Object)

### sync.modified([Object] Reference Object, [String] ModKey)

### sync.val([Object] Reference Object, [String] ModKey, [Any] NewValue*)

### sync.unModified([Object] Reference Object, [String] ModKey)

### sync.rawVal([Object] Reference Object, [String] ModKey, [Any] NewValue*)

## Macros
### sync.executeQuery

### sync.context

### sync.process

### sync.keySearch

### sync.reduce

### sync.result

### sync.eval

### sync.evalDice

### sync.defaultContext

### sync.traverse

# Game
{

  locals : [Object] Local Objects used only by the client

  players : [Sync Obj] List of active players

  config : [Sync Obj] Synchronized configuration options (and asset organization)

  entities : [Sync Obj] An Object of Sync Objects per Asset in GM Forge

  events : [Sync Obj] A list of Dice Roll Events

  components : [Array] List of Mods

  templates : [Object], Game Structure

  commands : [Object], A list of callbacks for custom commands (used for mods)

}

# BoardApi.pix