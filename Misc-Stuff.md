# Overview
GM Forge's is a nodejs server wrapped in electron, and uses JQuery for its front end display.


GM Forge runs on a custom built library 'framework' know as 'sync'.

Sync works like so.

You first instance a 'sync' object, using sync.obj() or sync.dummyObj().

Almost all UI elements are registered in sync. sync.render(\[ui-name\], function(\[sync obj\], \[dom element\], \[scope object\]));

## Global Helpers

duplicate([Object]) 
Deep copies data

ui_popOut([Object] Options, [Jquery] Content)

ui_prompt([Object] Options)

ui_dropMenu([Jquery] Dom Target, [Array] Option List, [Object] Options)

genInput([Object] Options)

genIcon([String] Icon, [String] Title)


## Tutorials

Making a "Programmed" Character Sheet

Creating a new Resource Type

Creating a new Map Event Type


# Hooks

hook.add("CallBackName", "This Hook Name", [function]);

### Initialize (initData)

### DrawWindow (popup, options, contentElement)

### OnDropCharacter  (char, app, scope, dataTransfer)