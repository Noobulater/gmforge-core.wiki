# Overview
GM Forge's is a nodejs server wrapped in electron, and uses JQuery for its front end display.


GM Forge runs on a custom built library 'framework' know as 'sync'.

Sync works like so.

You first instance a 'sync' object, using sync.obj() or sync.dummyObj().

Almost all UI elements are registered in sync. sync.render(\[ui-name\], function(\[sync obj\], \[dom element\], \[scope object\]));


## Code Examples

Character Importer Skeleton

Popup Color Prompt

Popup File Prompt

Popup Asset Prompt



## Tutorials

Making a "Programmed" Character Sheet

Creating a new Resource Type

Creating a new Map Event Type
