# Overview
GM Forge is written in Javascript, which makes it pretty easy to extend and work on. You will need to be familiar with [JQuery](https://jquery.com/) at the very least to begin modding in GM Forge. 

In this tutorial there will be snippets included for doing some basic things with your own code. If you ever want to see the ugly internals, just open up `public/bin/core.js` its cryptic, but human readable

# What is `sync`? 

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

### Code example

```
var newObj = sync.obj();
newObj.data = duplicate(game.templates.character);

var content = sync.newApp("ui_characterSummary");
newObj.addApp(content);

var popOut = ui_popOut({
  target: $("body"),
  id: "char-summary",
}, content);
```


# The Game Object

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

An Object of Sync Objects per Asset in GM Forge.

### `game.state` [Sync Obj]

An Object that controls the combat, tabs and weather settings for the game

### `game.components` [Array] 

List of Independent Mod popups (in the options/mods menu)

### `game.templates` [Object] 

Game Structure

### `game.commands`[Object] 

A list of callbacks for custom networked commands (used for mods)

# The `util` Object

The Util object contains a bunch of helper methods and saved data you might want to manipulate as a modder. By manipulating the `util` object you can change things such as

`util.resourceTypes` Types of Resources in GM Forge

`util.commands` A list of commands that will be networked together, using this you can network custom events between your clients

`util.events` a list of events that can be selected on a token to token basis (under events and triggers)

# Global `Helper` functions

`getPlayerCharacter([String] UserID*)`
Returns the asset if applicable, or returns an empty object `{}` if nothing is found. 

`getPlayerCharacterID([String] UserID*)`
Returns the assetID of whomever the character is impersonating, if UserID is not provided it assumes the local player

`getCookie([String] Cookie)`
Gets a cookie

`setCookie([String] Cookie, [String] Value, [Number] Timeout)`
Sets a cookie with a certain timeout

`hasSecurity([String] UserID, [String] Security Level, [Object] Security Data)`
Returns true if the user has this level of access, and returns false otherwise

`duplicate([Any] Any)`
Duplicates any object and returns a deep copied object


# Making a popup

`ui_popOut([Object] Options, [JQuery] Content)`

```
var imgList = $("<div>");

var pop = ui_popOut({
  target : $("body"),
  prompt : true,
  id : "icons-picker",
  align : "top",
  style : {"width" : assetTypes["filePicker"].width, "height" : assetTypes["filePicker"].height}
}, imgList);
```

# Making a prompt
`ui_popOut([Object] Options)`
```
ui_prompt({
  target : stampList,
  inputs : {"Name" : ""},
  click : function(ev, inputs){
    if (inputs["Name"].val() && inputs["Name"].val().trim()) {

    }
  }
});
```

# Making a dropdown
`ui_dropMenu([[JQuery] Parent, [Array] List, [Object] Options)`
```
var actionList = [];
actionList.push({
  name : "De-select targets",
  click : function(ev, ui) {
    util.unSelectTargets();
  }
});

var pop = ui_dropMenu($("body"), actionList, {id : "dice-action"});
```

# Making a Mod
Create a new folder in `/public/workshop` to store your mod in and add a sub directory `scripts`. Within scripts add a new heroImport.js file
```
sync.render("ui_heroImport", function(obj, app, scope) {
	var div = $("<div>");
	div.addClass("flex flexmiddle");
	div.text("Drop Files here to Import");

	div.on("dragover", function(e) {
		e.preventDefault();
		e.stopPropagation();
		$(this).addClass('boxinshadow');
	});

	div.on("dragleave", function(e) {
		e.preventDefault();
		e.stopPropagation();
		$(this).removeClass('boxinshadow');
	});
	div.unbind("drop");
	div.bind("drop", function(e) {
		e.stopPropagation();
		e.preventDefault();

		var files = e.originalEvent.dataTransfer.files;
		var multiple = (files.length > 1);
		for (var i=0; i<files.length; i++) {
			var reader = new FileReader();
			reader.ref = i;
			reader.onload = function(e2) {
				var rawText = e2.target.result;
				console.log(rawText);
				// parse XML to JSON
				// xmlToJson($.parseXML(rawText));
				var newCharacter = duplicate(game.templates.character || {});
				runCommand("createCharacter", newCharacter);
			}
			reader.readAsText(files[i]);
		}
		$(this).removeClass('boxinshadow');
	});

	return div;
});

game.components.push({
	name : "Hero Importer",
	ui : "ui_heroImport",
	basic : "Hero Lab importer",
	author : "You",
	w : 50,
	h : 50
});
```