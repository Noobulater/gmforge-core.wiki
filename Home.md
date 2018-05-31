# Overview
GM Forge runs on a custom built library 'framework' know as 'sync'.

Sync works like so.

You first instance a 'sync' object, using sync.obj() or sync.dummyObj().

Almost all UI elements are registered in sync. sync.render(\[ui-name\], function(\[sync obj\], \[dom element\], \[scope object\]));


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
