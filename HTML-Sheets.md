HTML Sheets allow you to create an interactive sheets using HTML code directly, with a couple of features and elements added to make hooking into GM Forge easy. 

# Condition Attributes
If you want to conditionally display a field or section, simply add a `cond='eval{}'` attribute to your DOM element, then insert a macro to determine whether or not it should display

# Eval/Traverse
If you want to evaluate a macro, you can simply wrap the macro in 
`eval{\<macro here\>}`
This can be used throughout the HTML sheet. If you are working with an actor, reference using long paths `@c.info.name` and with an element (previously know as items) with `@i.info.name`. 

If you want to inject saved HTML that exists on your actor/element, use `traverse{info.notes.current}` to navigate to the attribute data directly.

# Banks/Lists/Loops

## Bank
A bank is a "keyed" list, meaning you can reference the list using keys directly. (ex. `c.skills.history`). Any HTML you make under this element will be iterated and created for each valid key in the bank. 

%index% will be replaced with the current `key` being used

%path% will give you a path to use that can be used with traverse and eval

ex 
```html
  <bank class='flex scroll-y' summary-tab="Skills" scroll-save="sum-skill-scroll" target='skills'>
    <div class='flexrow flexbetween subtitle'>
      <input class='line flex lrmargin' target='skills.%index%.info.name'/>
      
      <select class='inactive middle smooth subtitle' target='skills.%index%.stat'>
        <option>WS</option>
        <option>BS</option>
        <option>S</option>
        <option>T</option>
        <option>Ag</option>
        <option>Int</option>
        <option>Per</option>
        <option>WP</option>
        <option>Fel</option>
      </select>
    </div>
  </bank>
```

## Lists
A list is simply an array, and can be used to manage things like inventory or spellbooks. It also uses it's child HTML to display each element within the list

%index% will be replaced with the current `key` being used

%path% will give you a path to use that can be used with traverse and eval

```html
  <list target='inventory' summary-tab="Gear" scroll-save="sum-inv-scroll" class='scroll-y subtitle alttext' style='max-height : 150px; color : rgb(235,225,210); background : radial-gradient(rgb(77, 42, 22), rgb(42, 21, 14));'>
    <div style='max-width : 260px' class='flexcolumn flex outlinebottom'>
      <div class='flexrow'> 
        <div class='flexrow outline smooth white' style='width : 40px;'>
          <ui name='ui_image' scope-lookup="inventory.%index%.info.img" scope-fit='cover'/>
        </div>
        <b class='line size2 lrpadding flex' edit="inventory.%index%.info.name" style='font-family : "Celestia Antiqua Std Bold"; min-height : 10px; min-width : 10px;'>traverse{inventory.%index%.info.name.current}</b>
      </div>
      <div class='flexrow flexbetween subtitle'>
        <div class='flexrow flexbetween flex'>
          <select class='inactive middle smooth' target='inventory.%index%.info.type' style='color : #333;'>
            <option value=''>None</option>
            <option>Basic</option>
            <option>Pistol</option>
            <option>Heavy</option>
            <option>Melee</option>
            <option>Thrown</option>
            <option>Armor</option>
            <option>Shield</option>
          </select>
          <div cond='eval{@%path%.tags.equipped}'>
            <select class='inactive middle smooth' cond="eval{'@%path%.info.type'!='Armor'}" target='inventory.%index%.equip.hands' style='color : #333;'>
              <option>One-Handed</option>
              <option>Two-Handed</option>
              <option selected="true">Other</option>
            </select>
          </div>
        </div>
      </div>
    </div>
  </list>
```

## Looping
Looping is pretty straight forward and currently only allows you to iterate on a number

```html
      <div class='flexrow flexbetween'>
        <b> Wounds eval{(@wounds < 0)?("(Critical)"):((@wounds < @c.counters.wounds.max)?(((@c.counters.wounds.max - @wounds) <= (#:T*2))?("(Light)"):("(Heavy)")):(""))} </b> 
        <text>
          <input target="counters.wounds" style='width : 20px; border-color:transparent;' class='line middle'/> / 
          <input target="counters.wounds" field="max" style='width : 20px; border-color:transparent;' class='line middle'/> 
        </text>
      </div>
      <loop class='flexrow flexbetween flexwrap' count="@c.counters.wounds.max">
        <div class='flex flexcolumn'>
          <div cond="eval{%index% < @wounds && (@c.counters.wounds.max - @wounds) <= (#:T*2)}" class='spadding flex outline smooth' style='background : rgb(45, 136, 45);'></div>
          <div cond="eval{%index% < @wounds && (@c.counters.wounds.max - @wounds) > (#:T*2)}" class='spadding flex outline smooth' style='background : rgb(170, 110, 57);'></div>
          <div cond="eval{%index% < @wounds*-1 && @wounds < 0}" class='spadding flex outline smooth' style='background : rgb(170, 57, 57);'></div>
          <div cond="eval{%index% >= ((@wounds)_0 - (@wounds)|0)}" class='spadding flex outline smooth'></div>
        </div>
      </loop>
```

# Click Logic

If you wrap some HTML in `\<click\>` elements, the parent of this element becomes a clickable button, one that can be used to do a variety of actions

## Chat Commands
```html
<chat text='I am a scary beast' flavor='Said the scary beast'>
```

## Rolling Dice

```html
<chat roll='d20'>
```

## Changing Attributes

```html
<setAttr>
```

## Affecting Targets

```html
<effect>
```

## Custom Chat Displays
```html
<display>
  EMBED YOUR CHAT HTML HERE
</display>
```