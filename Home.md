# Overview
GM Forge's is a nodejs server wrapped in electron, and uses JQuery for its front end display.


GM Forge runs on a custom built library 'framework' know as 'sync'.

Sync works like so.

You first instance a 'sync' object, using sync.obj() or sync.dummyObj().

Almost all UI elements are registered in sync. sync.render(\[ui-name\], function(\[sync obj\], \[dom element\], \[scope object\]));


## Code Examples

### Character Importer Skeleton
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

### Popup Color Prompt
```
  var primaryCol = sync.render("ui_colorPicker")(obj, app, {
    hideColor : true,
    custom : true,
    colorChange : function(ev, ui, value){
      var target = sync.traverse(game.config.data.organized, path);
      target.c = value;
      if (!scope.local) {
        game.config.sync("updateConfig");
      }
      else {
        game.config.update();
      }
      rebuildFolders();
    }
  });

  ui_popOut({
    target : colPreview,
    id : "piece-color",
  }, primaryCol);

```

### Popup File Prompt
```
  var imgList = sync.render("ui_filePicker")(obj, app, {
    filter : "js",
    change : function(ev, ui, value){
      sendAlert({text : "Loading Script " + value});

      $.ajax({
        url: value,
        error : function (data) {
          console.log(data);
        },
        dataType : "text",
        success: function (data){
          try {
            eval(data);
            sendAlert({text : "App Updated"});
          }
          catch (err) {
            sendAlert({text : "Console Error " + err});
          }
        }
      });
      layout.coverlay("template-picker");
    }
  });

  var pop = ui_popOut({
    target : $(this),
    prompt : true,
    id : "template-picker",
    align : "top",
    style : {"width" : assetTypes["filePicker"].width, "height" : assetTypes["filePicker"].height}
  }, imgList);
  pop.resizable();
});

```

### Popup Asset Prompt
```
  var content = sync.render("ui_assetPicker")(obj, app, {
    rights : "Visible",
    filter : "c",
    sessionOnly : true,
    hideCreate : true,
    select : function(ev, ui, ent, options){
      if (_down["16"]) {
        var content = sync.newApp("ui_characterSummary");
        ent.addApp(content);
        var popOut = ui_popOut({
          target: $(this),
          id: "char-summary-"+ent.id(),
        }, content);
      }
      else {
        data.context.c = ent.id();
        delete data.context.i;
        delete data.context.s;
        obj.update();
        layout.coverlay("ent-list");
      }
    }
  });

  var pop = ui_popOut({
    id : "ent-list",
    prompt : true,
    target : $(this),
    title : "Select Context",
    style : {width : "400px", height : "400px"}
  }, content);
```

### Prompt Example
```
      ui_prompt({
        target : $(this),
        inputs : {
          "New Action Name" : ""
        },
        click : function(ev, inputs){
          if (inputs["New Action Name"].val()) {
            if (titles[scope.mode] == "Actions") {
              ent.data._a = ent.data._a || {};
              ent.data._a[inputs["New Action Name"].val()] = {};
              obj.update();
            }
            else if (titles[scope.mode] == "Items") {
              ent.data.inventory[data.context.i]._a = ent.data.inventory[data.context.i]._a || {};
              ent.data.inventory[data.context.i]._a[inputs["New Action Name"].val()] = {};
              obj.update();
            }
            else if (titles[scope.mode] == "Spells") {
              ent.data.spellbook[data.context.spl]._a = ent.data.spellbook[data.context.spl]._a || {};
              ent.data.spellbook[data.context.spl]._a[inputs["New Action Name"].val()] = {};
              obj.update();
            }
          }
          else {
            sendAlert({text : "No Name Entered"});
          }
        }
      });
```


## Tutorials

Making a "Programmed" Character Sheet

Creating a new Resource Type

Creating a new Map Event Type
