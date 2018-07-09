# Overview
GM Forge is written in Javascript, which makes it pretty easy to extend and work on. In this tutorial there will be snippets included for doing some basic things with your own code. 

## What is `sync`? 

Sync is a custom library built in GM Forge to provide an easy way to update multiple UI at once to reflect changes to a common data object (so for instance, you change the "name" field on a character sheet, and want it to be updated automatically to multiple places at once).

To create new user interface that works with sync, You must first register function calls that will return a JQuery object. You can register a new `ui callback` by writing 

```
sync.render("ui_myNewInterface", function(obj, app, scope){
  return $("\<div\>");
});
```

then you can create a new application that uses this saved UI by calling `sync.newApp("ui_myNewInterface")` which also returns a JQuery Object with a unique `id` attribute. 

In addition, you can manually invoke this function by calling `sync.render("ui_myNewInterface")([Sync Object], [Dom Element], [Object])` which will return a new JQuery Object for you to use.

The `sync` object works as follows

1. Instance a `sync` object with `sync.obj()`
2. Assign data to `sync.obj()` by assigning the `data` field of the object (`var newObj = sync.obj(); newObj.data = {};`)
3. Instance a new application by instancing one with `sync.newApp("ui_myNewInterface")` and append it to something in the DOM (`var myNewApp = sync.newApp("ui_myNewInterface").appendTo(body)`)
4. Attach the new app by using `newObj.addApp(myNewApp)` which will automatically build a version of the UI

If you need to refresh all apps that are attached to `newObj` you can use the helper method `newObj.update()` or if you are networking changes to an existing asset, you can use `newObj.sync("updateAsset");`






## The Game Object

There is a global `game` object in GM Forge, which stores all your game related data such as assets, compendiums, music, chat log and more. This game object is broken down as follows

### `game.locals` [Object] 

A list of Local Objects used only by the client, useful for making temporary popup apps that preserve state.

notable `game.locals` objects

`games.locals["workshop"]` The object that stores your compendiums

`games.locals["gameList"]` The Array of all installed mod systems


### `game.players` [Sync Obj] 

List of active players, if they are in here they are currently connected

### `game.config` [Sync Obj] 

Synchronized configuration options (and asset organization)

### `game.entities` [Sync Obj]

An Object of Sync Objects per Asset in GM Forge

### `game.components` [Array] 

List of Independent Mod popups (in the options/mods menu)

### `game.templates` [Object] 

Game Structure

### `game.commands`[Object] 

A list of callbacks for custom networked commands (used for mods)
