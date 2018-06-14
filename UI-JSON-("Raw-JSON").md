# Overview
GM Forge uses a structured JSON file to display character sheets! This JSON file can be edited down to individual sheets

## "ui_processUI" Structure

### style : [Object]
A key-value pair of CSS styling that can be applied manually to each dom element

```
{[CSS Key] : [CSS Value]},
```

### classes :  [String]
The CSS Classes that are attached to this DOM element
```
flexrow
flexcolumn
flex
flex2
flex3
flexmiddle
flexaround
flexbetween

scroll-y
scroll-x

hover
hover2
hover3

highlight

outline
smooth

spadding
padding
lpadding

smargin
margin
lmargin
```


### hint : [String]
The hover text (not evaluated as macro)

### title : [Macro]
Hover text (evaluated as macro)

### tabs : [Object]
An Object representing the tabs and tab options of a Dom Element

### scrl : [String]
A tracker key for the scroll bar of this element (otherwise it will jump to the top every update)

### datalist : [Object]
A way of looping through a data object and generating UI for each key (Default key is %dataTarget% and %dataKey%) 
ex. looping through an inventory and creating an item dom element for each one

### click : [Object or String]
An object that can execute more complicated commands such as applying calculations, opening popups, or rolling actions
```
{
  action : [String], // Action "Identifier" that gets executed, only works with templated actions
  calc : [Object], // a list of {target : [String], eq : [Macro], cond : [Macro]}, objects that get applied to the sheet
}
```

### ui : [String]
A UI element to display, usually is paired with a 'target' field. This is how you hook into your own "sync.render" calls

### target : [String]
The data attribute to reference for this DOM Element. By default the dom element is `Name : Current Value / Max Value`

### edit : [Object]
Creates an editing field for the 'target' field of this DOM Element.

### name : [Macro]
A way of labeling each DOM element with a header

### value : [Macro]
A way of labeling each DOM element with a value

### cond : [Macro] 
A macro that determines if this will display

### passContext : [Boolean]
Exposes the context to the UI element, used in dice Displays

## Example of Datalist

```
{
  "classes": "flexrow flexaround",
  "target": "stats",
  "datalist": {
    "classes": "flexcolumn flexmiddle outline smooth",
    "display": [
      {
        "classes": "flexrow flexaround",
        "style": {
          "min-width": "60px"
        },
        "display": [
          {
            "classes": "inactive bold flex flexmiddle subtitle subtitle outlinebottom lrpadding",
            "display": [
              {
                "cond": "(@c.counters.exhaustion>(@c.%dataTarget%/10)f)?(0):(1)",
                "classes": "flexmiddle inactive",
                "name": "",
                "target": "%dataTarget%",
                "edit": {
                  "classes": "flexmiddle line middle",
                  "style": {
                    "width": "24px",
                    "border": "none"
                  },
                  "raw": true
                }
              },
              {
                "cond": "(@c.counters.exhaustion>(@c.%dataTarget%/10)f)?(1):(0)",
                "title": "Exhausted",
                "classes": "flexmiddle inactive destroy",
                "name": "",
                "target": "%dataTarget%",
                "edit": {
                  "classes": "flexmiddle line middle",
                  "style": {
                    "width": "24px",
                    "border": "none"
                  },
                  "raw": true
                }
              },
              {
                "value": "("
              },
              {
                "cond": "@c.counters.nn%dataKey%.name!=null",
                "name": "",
                "target": "counters.nn%dataKey%",
                "edit": {
                  "classes": "flexmiddle line bold subtitle",
                  "style": {
                    "width": "16px",
                    "text-align": "center"
                  },
                  "raw": true
                }
              },
              {
                "value": ")"
              }
            ]
          }
        ]
      },
      {
        "classes": "fit-x flexmiddle white bold hover2 spadding outlinebottom",
        "value": "@c.%dataTarget%",
        "click": {
          "action": "Stat Test",
          "msg": "tested @c.%dataTarget%.name",
          "options": {
            "threshold": "@c.%dataTarget%"
          }
        }
      },
      {
        "classes": "flexrow flexmiddle",
        "display": [
          {
            "title": "Rank 1",
            "target": "%dataTarget%",
            "ui": "ui_checkbox",
            "scope": {
              "saveInto": "%dataTarget%.modifiers.rank",
              "cond": "@c.%dataTarget%.modifiers.rank>=5",
              "checked": "5",
              "unchecked": "0",
              "style": {
                "width": "10px",
                "height": "10px"
              }
            }
          },
          {
            "title": "Rank 2",
            "target": "%dataTarget%",
            "ui": "ui_checkbox",
            "scope": {
              "saveInto": "%dataTarget%.modifiers.rank",
              "cond": "@c.%dataTarget%.modifiers.rank>=10",
              "checked": "10",
              "unchecked": "5",
              "style": {
                "width": "10px",
                "height": "10px"
              }
            }
          },
          {
            "title": "Rank 3",
            "target": "%dataTarget%",
            "ui": "ui_checkbox",
            "scope": {
              "saveInto": "%dataTarget%.modifiers.rank",
              "cond": "@c.%dataTarget%.modifiers.rank>=15",
              "checked": "15",
              "unchecked": "10",
              "style": {
                "width": "10px",
                "height": "10px"
              }
            }
          },
          {
            "title": "Rank 4",
            "target": "%dataTarget%",
            "ui": "ui_checkbox",
            "scope": {
              "saveInto": "%dataTarget%.modifiers.rank",
              "cond": "@c.%dataTarget%.modifiers.rank>=20",
              "checked": "20",
              "unchecked": "15",
              "style": {
                "width": "10px",
                "height": "10px"
              }
            }
          },
          {
            "title": "Rank 5",
            "target": "%dataTarget%",
            "ui": "ui_checkbox",
            "scope": {
              "saveInto": "%dataTarget%.modifiers.rank",
              "cond": "@c.%dataTarget%.modifiers.rank>=25",
              "checked": "25",
              "unchecked": "20",
              "style": {
                "width": "10px",
                "height": "10px"
              }
            }
          }
        ]
      },
      {
        "classes": "bold fit-x",
        "ui": "ui_link",
        "scope": {
          "name": "%dataKey%",
          "click": "ui_modifiers",
          "lookup": "%dataTarget%",
          "attr": {
            "modsOnly": true
          }
        }
      }
    ]
  }
}
```

### Examples of Click

Execute an Action
```
{
  "classes": "fit-x flexmiddle white bold hover2 spadding outlinebottom",
  "value": "@c.%dataTarget%",
  "click": {
    "action": "Stat Test",
    "msg": "tested @c.%dataTarget%.name",
    "options": {
      "threshold": "@c.%dataTarget%"
    }
  }
}
```

### Example of Talent List

```
{
  "classes": "flexcolumn lrmargin",
  "style": {
    "white-space": "normal"
  },
  "display": [
    {
      "target": "talents",
      "style": {
        "overflow-y": "auto",
        "overflow-x": "visible"
      },
      "datalist": {
        "classes": "flexrow flexbetween",
        "display": [
          {
            "classes": "link flex",
            "style": {
              "font-family": "Nodesto Caps Condensed",
              "font-size": "1.4em"
            },
            "title": "@%dataTarget%",
            "name": "",
            "target": "%dataTarget%",
            "value": "@c.%dataTarget%.name",
            "click": {
              "view": "talents"
            }
          },
          {
            "classes": "flexmiddle",
            "name": "",
            "target": "%dataTarget%",
            "link": "edit",
            "click": {
              "edit": "talents"
            }
          },
          {
            "classes": "flexmiddle destroy",
            "name": "",
            "link": "trash",
            "click": {
              "delete": true,
              "target": "%dataTarget%"
            }
          }
        ]
      }
    },
    {
      "classes": "flexrow flexmiddle",
      "display": [
        {
          "classes": "bold",
          "name": "New Feature"
        },
        {
          "classes": "bold flexmiddle create",
          "style": {
            "cursor": "pointer"
          },
          "icon": "plus",
          "click": {
            "create": "talents"
          }
        }
      ]
    }
  ]
}
```