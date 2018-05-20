### Getting Started

## Overview
GM Forge runs on a custom built library 'framework' know as 'sync'.

Sync works like so.

You first instance a 'sync' object, using sync.obj() or sync.dummyObj().

Almost all UI elements are registered in sync. sync.render(\<ui-name\>, function(\<sync obj\>, \<dom element\>, \<scope object\>));


## Sync

### Helpers
`
render

newApp

updateApp

update

rebuildApp

replaceApps
`
### Instancing
`
dummyObj

obj
`
### Value Referencing
`
newValue

modifier

removeModifier

clamped

modified

val

unModified

rawVal
`

### Macros
`
executeQuery

context

process

keySearch

reduce

result

eval

evalDice

defaultContext

traverse
`
### Sync Object
`
addApp(DomID)

id()

removeApp(DomID)

sync(Command)

update()

listen

_apps

_lid

_uid

`
## Blah blah