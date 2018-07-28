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

If you wrap some HTML in `<click>` elements, the parent of this element becomes a clickable button, one that can be used to do a variety of actions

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


### Inventory Example
```html 
        <list target='inventory' connect="inventorySort">
          <div>
            <div class='flexrow'> 
              <div class='flexrow outline smooth' style='width : 100px;'>
                <ui name='ui_image' scope-lookup="inventory.%index%.info.img" scope-fit='cover'/>
              </div>
              <div class='flexcolumn flex outlinebottom'>
                <div class='flexrow flexbetween'>
                  <b class='line size2 lrpadding flex' edit="inventory.%index%.info.name" style='font-family : "Celestia Antiqua Std Bold"; min-height : 10px; min-width : 10px;'>traverse{inventory.%index%.info.name.current}</b>
                  <div class='flexrow'>
                    <div class='flexrow flexmiddle'>
                      <div>
                        <span class='glyphicon glyphicon-search link' width='400px' height='400px'>
                          <click>
                            <popout title='traverse{inventory.%index%.info.name.current}'>
                              <div class='flex sheet1 spadding' style='font-family : "ColumbusMTStd-Semibold"'>
                                traverse{inventory.%index%.info.notes.current}
                              </div>
                            </popout>
                          </click>
                        </span>
                        <span class='glyphicon glyphicon-edit link'>
                          <click>
                            <change target="inventory.%index%"></change>
                          </click>
                        </span>
                        <span class='glyphicon glyphicon-trash link destroy'>
                          <click>
                            <delete target="inventory.%index%"></delete>
                          </click>
                        </span>
                      </div>
                    </div>
                  </div>
                </div>
                <div class='flexrow flexbetween subtitle'>
                  <div class='flexrow flexmiddle lrmargin'>
                    <div class='flexrow flexmiddle bold'>x<input class='lrmargin line middle' target='inventory.%index%.info.quantity' style='width : 24px;'/></div>
                    <div class='flexrow flexmiddle bold'><input class='lrmargin line middle' target='inventory.%index%.info.weight' style='width : 24px;'/>kg</div>
                  </div>        
                  <div class='flexrow flexbetween flex'>
                    <select class='inactive middle smooth' target='inventory.%index%.info.type'>
                      <option value=''>None</option>
                      <option>Basic</option>
                      <option>Pistol</option>
                      <option>Heavy</option>
                      <option>Melee</option>
                      <option>Thrown</option>
                      <option>Armor</option>
                      <option>Shield</option>
                    </select>
                    <div class='flexrow' cond='eval{@%path%.tags.equipped}'>
                      <select class='inactive middle smooth' cond="eval{'@%path%.info.type'!='Armor'}" target='inventory.%index%.equip.hands'>
                        <option>One-Handed</option>
                        <option>Two-Handed</option>
                        <option selected="true">Other</option>
                      </select>
                    </div>
                  </div>                  
                  <button class='background alttext flexmiddle' cond='eval{!@%path%.tags.equipped}'>
                    Equip
                    <click>
                      <setAttr target="inventory.%index%.tags.equipped" value='1'/>
                    </click>
                  </button>
                  <button class='background alttext flexmiddle' cond='eval{@%path%.tags.equipped}'>
                    Un-Equip
                    <click>
                      <setAttr target="inventory.%index%.tags.equipped" value='0'/>
                    </click>
                  </button>
                  <button class='background alttext flexmiddle' cond='traverse{inventory.%index%.weapon.damage.current}'>
                    Damage
                    <click>
                      <prompt align="right">
                        <b>Modifier (traverse{inventory.%index%.weapon.damage.current})</b>
                        <userinput class='middle' varname="modifier"/>
                        <var pen='@%path%.weapon.pen' fell='@%path%.weapon.fell' holy='@%path%.weapon.holy'/>
                      </prompt>
                      <chat flavor='traverse{inventory.%index%.info.name.current} Damage' roll="traverse{inventory.%index%.weapon.damage.current} + @modifier"/>
                    </click>
                  </button>
                </div>
                <div class='flexrow flexbetween flex' cond='eval{@%path%.tags.equipped}'>
                  <div class='flexcolumn flex lrpadding' style='min-height : 60px;' edit='inventory.%index%.info.notes' cond="eval{'@%path%.info.type' == 'None' || '@%path%.info.type' == '0'}"> 
                    traverse{inventory.%index%.info.notes.current}
                  </div>
                  <div class='flexrow flexbetween flexwrap subtitle lrmargin' cond="eval{'@%path%.info.type'!='Armor' && '@%path%.info.type'!='Shield' && '@%path%.info.type'!='Melee' && '@%path%.info.type' != 'None' && '@%path%.info.type' != '0'}">
                    <div class='flexrow flexmiddle'>RNG<input class='lrmargin middle line' target='inventory.%index%.weapon.range' style='width : 40px;'/></div>
                    <div class='flexrow flexmiddle'>DMG<input class='lrmargin middle line' target='inventory.%index%.weapon.damage' style='width : 40px;'/></div>
                    <div class='flexrow flexmiddle'>PEN<input class='lrmargin middle line' target='inventory.%index%.weapon.pen' style='width : 40px;'/></div>
                    <div class='flexrow flexmiddle'>HOL<input class='lrmargin middle line' target='inventory.%index%.weapon.holy' style='width : 40px;'/></div>
                    <div class='flexrow flexmiddle'>FEL<input class='lrmargin middle line' target='inventory.%index%.weapon.fell' style='width : 40px;'/></div>
                    <div class='flexrow flexmiddle'>ROF<input class='lrmargin middle line' target='inventory.%index%.weapon.rof' style='width : 40px;'/></div>
                    <div class='flexrow flexmiddle'>CLP<input class='lrmargin middle line' target='inventory.%index%.weapon.ammo' style='width : 40px;'/></div>
                    <div class='flexrow flexmiddle'>RLD<input class='lrmargin middle line' target='inventory.%index%.weapon.reload' style='width : 40px;'/></div>
                  </div>
                  <div class='flexcolumn flexaround subtitle lrmargin inactive outline smooth' cond="eval{'@%path%.info.type'=='Armor' || '@%path%.info.type'=='Shield'}" style='width:80px; height : 80px; background-image : url("/content/outline.png"); background-size : contain; background-position : center; background-repeat : no-repeat;'>
                    <div class='flexrow flexaround'>
                      <input class='lrmargin middle' target='inventory.%index%.equip.armorH' style='width : 20px;'/>
                    </div>
                    <div class='flexrow flexaround'>
                      <input class='lrmargin middle' target='inventory.%index%.equip.armorAR' style='width : 20px;'/>
                      <input class='lrmargin middle' target='inventory.%index%.equip.armorB' style='width : 20px;'/>
                      <input class='lrmargin middle' target='inventory.%index%.equip.armorAL' style='width : 20px;'/>
                    </div>
                    <div class='flexrow flexaround'>
                      <input class='lrmargin middle' target='inventory.%index%.equip.armorLR' style='width : 20px;'/>
                      <input class='lrmargin middle' target='inventory.%index%.equip.armorLL' style='width : 20px;'/>
                    </div>
                  </div>
                  <div class='flexrow subtitle flex' cond="eval{'@%path%.info.type'=='Armor' || '@%path%.info.type'=='Shield'}">
                    <div class='flex'></div>
                    <div class='flexcolumn'>
                      <button class='background alttext outline smooth hover2 flexmiddle' cond='eval{@%path%.tags.equipped}'>
                        Armor On
                        <click>
                          <setAttr target="counters.armorH" value='eval{@%path%.equip.armorH}'/>
                          <setAttr target="counters.armorAR" value='eval{@%path%.equip.armorAR}'/>
                          <setAttr target="counters.armorB" value='eval{@%path%.equip.armorB}'/>
                          <setAttr target="counters.armorAL" value='eval{@%path%.equip.armorAL}'/>
                          <setAttr target="counters.armorLR" value='eval{@%path%.equip.armorLR}'/>
                          <setAttr target="counters.armorLL" value='eval{@%path%.equip.armorLL}'/>
                        </click>
                      </button>
                      <button class='background alttext outline smooth hover2 flexmiddle' cond='eval{@%path%.tags.equipped}'>
                        Armor Off
                        <click>
                          <setAttr target="counters.armorH" value='0'/>
                          <setAttr target="counters.armorAR" value='0'/>
                          <setAttr target="counters.armorB" value='0'/>
                          <setAttr target="counters.armorAL" value='0'/>
                          <setAttr target="counters.armorLR" value='0'/>
                          <setAttr target="counters.armorLL" value='0'/>
                        </click>
                      </button>
                    </div>
                  </div>
                  <div class='flexrow flexwrap lrmargin' cond="eval{'@%path%.info.type'=='Melee'}">
                    <div class='flexrow flexmiddle' style='width : 100px;'>eval{@%path%.weapon.damage.name}<input class='lrmargin line' target='inventory.%index%.weapon.damage' style='width : 40px;'/></div>
                    <div class='flexrow flexmiddle' style='width : 100px;'>eval{@%path%.weapon.pen.name}<input class='lrmargin line' target='inventory.%index%.weapon.pen' style='width : 40px;'/></div>
                    <div class='flexrow flexmiddle' style='width : 100px;'>eval{@%path%.weapon.holy.name}<input class='lrmargin line' target='inventory.%index%.weapon.holy' style='width : 40px;'/></div>
                    <div class='flexrow flexmiddle' style='width : 100px;'>eval{@%path%.weapon.fell.name}<input class='lrmargin line' target='inventory.%index%.weapon.fell' style='width : 40px;'/></div>
                  </div>
                  <div class='flexrow subtitle'>
                    <div class='flexcolumn middle' cond="eval{'@%path%.info.type'!='Armor' && '@%path%.info.type'!='Shield' && '@%path%.info.type'!='None' && '@%path%.info.type'!='0'}">
                      <button class='background alttext'>
                        eval{'@%path%.info.type'=="Melee"?'Single':'Single'}
                        <click>
                          <prompt align="right">
                            <b>Modifier</b>
                            <userinput class='middle' varname="modifier" value='10'/>
                            <b>Threshold</b>
                            <userinput class='middle' varname="threshold" value="'@%path%.info.type'=='Melee'?@WS:@BS"/>
                          </prompt>
                          <chat roll="d100 - @modifier - (@size * 10)" flavor="traverse{inventory.%index%.info.name.current} Attack!" roll-ui="ui_statTest">
                            <var degBonus="((@nneval{'@%path%.info.type'=='Melee'?'WS':'BS'})/2)f"/>
                            <pull modifier="@size"/>
                            <save total="@total" threshold="@threshold" modifier="@modifier" hitpoint='(@total-(@total/10)f*10)*10+(@total/10)f' degBonus="((@nneval{'@%path%.info.type'=='Melee'?'WS':'BS'})/2)f"/>
                          </chat>
                          <chat>
                            <display>
                              <div class='subtitle lrpadding flexrow flexmiddle flexwrap' cond='eval{@total<=@threshold}'>
                                <!--Head Shot-->
                                <div cond="eval{@hitpoint<=10}">
                                  <b>Head</b>
                                </div>

                                <!--Right Arm Shot-->
                                <div cond="eval{@hitpoint>10 && @hitpoint<20}">
                                  <b>Right Arm</b>
                                </div>


                                <!--Body Shot-->
                                <div cond="eval{@hitpoint>30 && @hitpoint<70}">
                                  <b>Body</b>
                                </div>


                                <!--Left Arm Shot-->
                                <div cond="eval{@hitpoint>20 && @hitpoint<30}">
                                  <b>Left Arm</b>
                                </div>


                                <!--Right Leg Shot-->
                                <div cond="eval{@hitpoint>70 && @hitpoint<85}">
                                  <b>Right Leg</b>
                                </div>


                                <!--Left Leg Shot-->
                                <div cond="eval{@hitpoint>=85 && @hitpoint<=100}">
                                  <b>Left Leg</b>
                                </div>
                              </div>
                            </display>
                          </chat>
                        </click>
                      </button>
                      <button class='background alttext'>
                        eval{'@%path%.info.type'=="Melee"?'Semi':'Semi'}
                        <click>
                          <prompt align="right">
                            <b>Modifier</b>
                            <userinput class='middle' varname="modifier"/>
                            <b>Threshold</b>
                            <userinput class='middle' varname="threshold" value="'@%path%.info.type'=='Melee'?@WS:@BS"/>
                          </prompt>
                          <chat roll="d100 - @modifier - (@size * 10)" flavor="traverse{inventory.%index%.info.name.current} Attack!" roll-ui="ui_statTest">
                            <var degBonus="((@nneval{'@%path%.info.type'=='Melee'?'WS':'BS'})/2)f" degreeTick="2"/>
                            <pull modifier="@size"/>
                            <save total="@total" threshold="@threshold" modifier="@modifier" hitpoint='(@total-(@total/10)f*10)*10+(@total/10)f' degBonus="((@nneval{'@%path%.info.type'=='Melee'?'WS':'BS'})/2)f" degreeTick="2"/>
                          </chat>
                          <chat>
                            <display>
                              <div class='subtitle lrpadding flexrow flexmiddle flexwrap' cond='eval{@total<=@threshold}'>
                                <!--Head Shot-->
                                <div cond="eval{@hitpoint<=10}">
                                  <b>Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+1*(@degreeTick)_1)}">, Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+2*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+3*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+4*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+5*(@degreeTick)_1)}">, Body</b>
                                  <loop count='(((@threshold-@total)/10)c+@degBonus)-(1+4*(@degreeTick)_1)'>
                                    <b>, Body</b>
                                  </loop>
                                </div>

                                <!--Right Arm Shot-->
                                <div cond="eval{@hitpoint>10 && @hitpoint<20}">
                                  <b>Right Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+1*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+2*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+3*(@degreeTick)_1)}">, Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+4*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+5*(@degreeTick)_1)}">, Arm</b>
                                  <loop count='(((@threshold-@total)/10)c+@degBonus)-(1+4*(@degreeTick)_1)'>
                                    <b>, Arm</b>
                                  </loop>
                                </div>


                                <!--Body Shot-->
                                <div cond="eval{@hitpoint>30 && @hitpoint<70}">
                                  <b>Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+1*(@degreeTick)_1)}">, Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+2*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+3*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+4*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+5*(@degreeTick)_1)}">, Body</b>
                                  <loop count='(((@threshold-@total)/10)c+@degBonus)-(1+4*(@degreeTick)_1)'>
                                    <b>, Body</b>
                                  </loop>
                                </div>


                                <!--Left Arm Shot-->
                                <div cond="eval{@hitpoint>20 && @hitpoint<30}">
                                  <b>Left Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+1*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+2*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+3*(@degreeTick)_1)}">, Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+4*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+5*(@degreeTick)_1)}">, Arm</b>
                                  <loop count='(((@threshold-@total)/10)c+@degBonus)-(1+4*(@degreeTick)_1)'>
                                    <b>, Arm</b>
                                  </loop>
                                </div>


                                <!--Right Leg Shot-->
                                <div cond="eval{@hitpoint>70 && @hitpoint<85}">
                                  <b>Right Leg</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+1*(@degreeTick)_1)}">, Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+2*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+3*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+4*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+5*(@degreeTick)_1)}">, Body</b>
                                  <loop count='(((@threshold-@total)/10)c+@degBonus)-(1+4*(@degreeTick)_1)'>
                                    <b>, Body</b>
                                  </loop>
                                </div>


                                <!--Left Leg Shot-->
                                <div cond="eval{@hitpoint>=85 && @hitpoint<=100}">
                                  <b>Left Leg</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+1*(@degreeTick)_1)}">, Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+2*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+3*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+4*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+5*(@degreeTick)_1)}">, Body</b>
                                  <loop count='(((@threshold-@total)/10)c+@degBonus)-(1+4*(@degreeTick)_1)'>
                                    <b>, Body</b>
                                  </loop>
                                </div>
                              </div>
                            </display>
                          </chat>
                        </click>
                      </button>
                      <button class='background alttext'>
                        eval{'@%path%.info.type'=="Melee"?'Lightning':'Full'}
                        <click>
                          <prompt align="right">
                            <b>Modifier</b>
                            <userinput class='middle' varname="modifier" value='-10'/>
                            <b>Threshold</b>
                            <userinput class='middle' varname="threshold" value="'@%path%.info.type'=='Melee'?@WS:@BS"/>
                          </prompt>
                          <chat roll="d100 - @modifier - (@size * 10)" flavor="traverse{inventory.%index%.info.name.current} Attack!" roll-ui="ui_statTest">
                            <var degBonus="((@nneval{'@%path%.info.type'=='Melee'?'WS':'BS'})/2)f" degreeTick="1"/>
                            <pull modifier="@size"/>
                            <save total="@total" threshold="@threshold" modifier="@modifier" hitpoint='(@total-(@total/10)f*10)*10+(@total/10)f' degBonus="((@nneval{'@%path%.info.type'=='Melee'?'WS':'BS'})/2)f" degreeTick="1"/>
                          </chat>
                          <chat>
                            <display>
                              <div class='subtitle lrpadding flexrow flexmiddle flexwrap' cond='eval{@total<=@threshold}'>
                                <!--Head Shot-->
                                <div cond="eval{@hitpoint<=10}">
                                  <b>Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+1*(@degreeTick)_1)}">, Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+2*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+3*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+4*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+5*(@degreeTick)_1)}">, Body</b>
                                  <loop count='(((@threshold-@total)/10)c+@degBonus)-(1+4*(@degreeTick)_1)'>
                                    <b>, Body</b>
                                  </loop>
                                </div>

                                <!--Right Arm Shot-->
                                <div cond="eval{@hitpoint>10 && @hitpoint<20}">
                                  <b>Right Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+1*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+2*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+3*(@degreeTick)_1)}">, Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+4*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+5*(@degreeTick)_1)}">, Arm</b>
                                  <loop count='(((@threshold-@total)/10)c+@degBonus)-(1+4*(@degreeTick)_1)'>
                                    <b>, Arm</b>
                                  </loop>
                                </div>


                                <!--Body Shot-->
                                <div cond="eval{@hitpoint>30 && @hitpoint<70}">
                                  <b>Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+1*(@degreeTick)_1)}">, Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+2*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+3*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+4*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+5*(@degreeTick)_1)}">, Body</b>
                                  <loop count='(((@threshold-@total)/10)c+@degBonus)-(1+4*(@degreeTick)_1)'>
                                    <b>, Body</b>
                                  </loop>
                                </div>


                                <!--Left Arm Shot-->
                                <div cond="eval{@hitpoint>20 && @hitpoint<30}">
                                  <b>Left Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+1*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+2*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+3*(@degreeTick)_1)}">, Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+4*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+5*(@degreeTick)_1)}">, Arm</b>
                                  <loop count='(((@threshold-@total)/10)c+@degBonus)-(1+4*(@degreeTick)_1)'>
                                    <b>, Arm</b>
                                  </loop>
                                </div>


                                <!--Right Leg Shot-->
                                <div cond="eval{@hitpoint>70 && @hitpoint<85}">
                                  <b>Right Leg</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+1*(@degreeTick)_1)}">, Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+2*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+3*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+4*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+5*(@degreeTick)_1)}">, Body</b>
                                  <loop count='(((@threshold-@total)/10)c+@degBonus)-(1+4*(@degreeTick)_1)'>
                                    <b>, Body</b>
                                  </loop>
                                </div>


                                <!--Left Leg Shot-->
                                <div cond="eval{@hitpoint>=85 && @hitpoint<=100}">
                                  <b>Left Leg</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+1*(@degreeTick)_1)}">, Head</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+2*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+3*(@degreeTick)_1)}">, Body</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+4*(@degreeTick)_1)}">, Arm</b>
                                  <b cond="eval{(((@threshold-@total)/10)c+@degBonus)>=(1+5*(@degreeTick)_1)}">, Body</b>
                                  <loop count='(((@threshold-@total)/10)c+@degBonus)-(1+4*(@degreeTick)_1)'>
                                    <b>, Body</b>
                                  </loop>
                                </div>
                              </div>
                            </display>
                          </chat>
                        </click>
                      </button>
                    </div>
                  </div>
                </div>
                <b class='middle lrpadding' edit="inventory.%index%.info.specials.current" style='font-family : "Celestia Antiqua Std Bold";'>traverse{inventory.%index%.info.specials.current}</b>
              </div>
            </div>
          </div>
        </list>
```

### Bank Example
```html
            <bank class='scroll-y' scroll-save="traits" target='traits' style='height : 70px;'>
              <div>
                <div class='flexbetween'>
                  <b class='link' style='font-family : "Celestia Antiqua Std Bold";'>
                    eval{@%path%.info.name}
                    <click>
                      <delete cond="eval{@%path%.hidden != 0}" target="traits.%index%.hidden"></delete>
                      <setAttr cond="eval{@%path%.hidden == 0}" target="traits.%index%.hidden" value="true"></setAttr>
                    </click>
                  </b>
                  <div>
                    <span class='glyphicon glyphicon-edit link'>
                      <click>
                        <change target="traits.%index%"></change>
                      </click>
                    </span>
                    <span class='glyphicon glyphicon-trash destroy link'>
                      <click>
                        <delete target="traits.%index%"></delete>
                      </click>
                    </span>
                  </div>
                </div>
                <div cond="eval{@%path%.hidden == 0}" class='flexbetween lrpadding outlinebottom' edit="traits.%index%.info.notes.current" style='margin-bottom : 1.0em; min-height : 12px;'>
                  <b>traverse{traits.%index%.info.notes.current}</b>
                </div>
              </div>
            </bank>
```