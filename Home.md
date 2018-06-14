# Overview
GM Forge's is a nodejs server wrapped in electron, and uses JQuery for its front end display.


GM Forge runs on a custom built library 'framework' know as 'sync'.

Sync works like so.

You first instance a 'sync' object, using sync.obj() or sync.dummyObj().

Almost all UI elements are registered in sync. sync.render(\[ui-name\], function(\[sync obj\], \[dom element\], \[scope object\]));


## Code Examples

Character Importer Skeleton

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
}); // first action is the default)
```

Popup Color Prompt

Popup File Prompt

Popup Asset Prompt



## Tutorials

Making a "Programmed" Character Sheet

Creating a new Resource Type

Creating a new Map Event Type
