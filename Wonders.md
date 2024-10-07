Wonders are state-bound "features" that provide a buff to the nation controlling them, alongside a little bit of lore. Their effects are doubled if the state is the owner's capital, and halved if it is not a core.

**ADDING YOUR OWN WONDER**

They're a *tad* tricky as they're coded to be dynamic. The way it works is that the actual *values* of the wonder's modifiers are stored in the state itself! This means they can be easily altered by script.

1/ **Define your wonder's modifiers**
Head to `dynamic_modifiers/LOK_dynamic_modifiers` and find the `lok_wonder_modifier` entry.
Add a block for the name of your wonder modifiers, formatted like so:
```
[modifier 1] = wonder_[WONDER ID]_modifier_0
[modifier 2] = wonder_[WONDER ID]_modifier_1
etc...
```
For the [WONDER ID], just see what the ID of the latest block is and add 1.

2/ **Define your wonder's values**
Head to `on_actions/LOK_on_actions` and find Line 87. This is where we define the actual *values* of those modifiers.
Add a block of modifiers formatted like so:
```
[THE STATE ID OF THE WONDER] = {
      set_variable = { wonder = [WONDER ID] }
      add_to_array = { array = wonder_modifiers_values value = [VALUE OF MODIFIER 1] }
      add_to_array = { array = wonder_modifiers_values value = [VALUE OF MODIFIER 2] }
      etc...
}
```
So you have *as many add_to_arrays* as there are modifiers for your wonder

3/ **Define loc and GFX**
Then its just a matter of defining the picture. Go to `interface/wonder_icon.gfx` and add the proper entry with the icon for your wonder.
For the loc, go to `localisation/english/wonders_l_english.yml` and add a line for `var_wonder.[WONDER ID]` and a line for `var_wonder_desc.[WONDER ID]`

And there you go! The modifiers will automatically be doubled or halved based on if the state is a capital or non-core.