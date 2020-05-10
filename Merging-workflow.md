# Contents
- [First step](#first-step)  
- [Clipnodes Reduction](#clipnodes-reduction)  
  - [Delete Hull 2](#delete-hull-2)
  - [Unused Model Hulls](#unused-model-hulls)
- [Other limits](#other-limits)  
- [Ripenting](#ripenting)  
  - [Testing](#testing)
  - [Special Targets](#special-targets)

# First step

Let's say you want to merge echoes14.bsp and echoes14b.bsp together. First, try merging without any special options.  

`bspguy merge test.bsp -maps "echoes14, echoes14b"`

After the process finishes, you'll see some stats about the new map file.

```
 Data Type     Current / Max       Fullness
------------  -------------------  --------
models             153 / 4096         3.7%
planes           14831 / 65535       22.6%
vertexes         31226 / 65535       47.6%
nodes            11647 / 32768       35.5%
texinfos          7091 / 32767       21.6%
faces            20846 / 65535       31.8%
clipnodes        33577 / 32767      102.5%  (OVERFLOW!!!)
leaves            7537 / 65536       11.5%
marksurfaces     28153 / 65536       43.0%
surfedges        98479 / 512000      19.2%
edges            52964 / 512000      10.3%
textures           272 / 4096         6.6%
lightdata          2.6 / 48.0  MB     5.4%
visdata            2.7 / 8.0   MB    34.0%
entities          1760 / 8192        21.5%
```
In this case, there were too many clipnodes in each map and they don't fit in the result file. They _almost_ fit though. Read below to see what can be done about this.

# Clipnodes reduction

## Delete Hull 2
The easiest way to reduce clipnodes is to try adding the `-nohull2` option while merging.  

`bspguy merge test.bsp -maps "echoes14, echoes14b" -nohull2`  
```
 Data Type     Current / Max       Fullness
------------  -------------------  --------
...
clipnodes        23121 / 32767       70.6%
...
```
Problem solved! However, you shouldn't use this option for maps that have large monsters of func_pushables. If you do, collision will be broken for those entities.

Let's say one of the maps being merged _did_ have large monsters, and the other didn't. In that case you can strip hull 2 from one of the maps before doing the merge, and still get a large reduction in clipnodes.  
```
bspguy noclip echoes14 -hull 2 -o echoes14_nohull2
bspguy merge test.bsp -maps "echoes14_nohull2, echoes14b"
```
```
 Data Type     Current / Max       Fullness
------------  -------------------  --------
...
clipnodes        28473 / 32767       86.9%
...
```
Now let's say that _both_ maps have large monsters. Read the next section to see how to deal with that.

## Unused Model Hulls
If you can't delete all of hull 2 (or if that's not enough) then you need to start selectively removing clipnodes from specific models in the map. The `info` command will tell you which models are worth considering.  
`bspguy info echoes14 -limit clipnodes`  
```
       Classname                  Targetname          Model  Clipnodes   Usage
-------------------------  -------------------------  -----  ----------  --------
worldspawn                                            *0          10733    66.0%
func_rotating                                         *34           360     2.2%
func_rotating                                         *22           359     2.2%
func_rotating                                         *35           359     2.2%
func_rotating                                         *38           359     2.2%
func_rotating                                         *79           355     2.2%
func_rotating                                         *10           346     2.1%
func_rotating                                         *11           346     2.1%
func_rotating                                         *24           346     2.1%
func_wall                                             *62           206     1.3%
```
Nothing can be done about worldspawn, but those func_rotating entities look like good candidates. After opening the map in BSP Viewer you can see that those are the ceiling fans in the garage area.  

There's no way a large monster is going to be able to reach these fans normally, so let's delete hull 2 on these specific fan models, and try merging again.  
(you might want to start using a script to run these commands)
```
copy echoes14.bsp echoes14_temp.bsp
bspguy noclip echoes14_temp -hull 2 -model 34
bspguy noclip echoes14_temp -hull 2 -model 22
bspguy noclip echoes14_temp -hull 2 -model 35
bspguy noclip echoes14_temp -hull 2 -model 38
bspguy noclip echoes14_temp -hull 2 -model 79
bspguy noclip echoes14_temp -hull 2 -model 10
bspguy noclip echoes14_temp -hull 2 -model 11
bspguy noclip echoes14_temp -hull 2 -model 24
bspguy merge test.bsp -maps "echoes14_temp, echoes14b"
```
```
 Data Type     Current / Max       Fullness
------------  -------------------  --------
...
clipnodes        32653 / 32767       99.7%
...
```
Just barely!

Out of curiosity, let's check the other map:  
`bspguy info echoes14b -limit clipnodes`
```
       Classname                  Targetname          Model  Clipnodes   Usage
-------------------------  -------------------------  -----  ----------  --------
worldspawn                                            *0          11949    69.0%
func_train                 jet1                       *39          1479     8.5%
func_train                 jet2                       *17          1474     8.5%
func_train                 tonk                       *42           971     5.6%
func_illusionary           to_il                      *37           114     0.7%
func_breakable                                        *25            69     0.4%
func_conveyor                                         *20            69     0.4%
func_conveyor                                         *21            69     0.4%
func_breakable                                        *22            69     0.4%
func_breakable                                        *23            69     0.4%
```

`jet1`, `jet2` and `tonk` are hogging tons of clipnodes! Aren't those just cinematic props you see outside the window?  

If you check in-game, you'll see that not only are those entities unreachable, but they have collision disabled anyway. You can walk right through the `tonk` and all the other vehicles outside.

Also, why does that func_illusionary have _any_ clipnodes? func_illusionary is supposed to be non-solid. I guess someone forgot to compile the map with `-clipeconomy`.  

I think it's safe to say we can delete _all_ the clipnode hulls for those entities. They're useless!
```
copy echoes14b.bsp echoes14b_temp.bsp
bspguy noclip echoes14b_temp -model 39
bspguy noclip echoes14b_temp -model 17
bspguy noclip echoes14b_temp -model 42
bspguy noclip echoes14b_temp -model 37
bspguy merge test.bsp -maps "echoes14_temp, echoes14b_temp"
```
```
 Data Type     Current / Max       Fullness
------------  -------------------  --------
...
clipnodes        28615 / 32767       87.3%
...
```
Much better.

That's all bspguy can help with for now. In the future I want to add commands for simplifying the clipnodes for a model, instead of deleting them entirely.  Sometimes you'll see a model that has tons of clipnodes, but only really needs a bounding box to work properly. In those cases you might be able to use a point entity for collision, but that can be a lot of work if the entity is movable.

# Other limits

Other limits you are likely to hit are `nodes`, `vertexes`, and `marksurfaces`. These all have the same culprit - too many polygons and/or complicated structures in the map. The only way to reduce these is to outright delete BSP models.  

Sometimes, models are duplicated in the map and used all over the map (e.g. picard coins in kh). Duplicated models can be merged and used across multiple entities, but there are side effects to that. Decals and lighting will also be duplicated on each entity that uses that model, but that might be worth the reduction in vertexes/nodes/etc.

bspguy can't help with any of this yet, but the plan is to add commands to:
- Delete, merge, or replace BSP models.
- Export a BSP model to MDL so you can use it as a point entity.
- Merge adjacent faces to make use of the new face subdivision limit (this one might be impossible, not sure).

# Ripenting
By default, the input maps are assumed to be part of a series. Level changes and other things are updated so that the merged maps can be played one after another. These changes include:
- Add a custom keyvalue to each entity (`$s_bspguy_map_source`) to indicate which map it came from.
- Rename any entities that have the same name as an entity in a separate map.
- Replace trigger_auto with trigger_relay
- Replace monster_* with squadmaker to prevent too many monsters being active at once.
  - will break certain monsters that have special keyvalues (apache, osprey, etc.)
- Disable spawn points in all but the first map.
- Replace trigger_changelevel with a trigger_relay and/or trigger_once
  - deletes spawn points and monsters in the current map
    - 6 trigger_conditions check if the origin of each entity is inside bounding box of the map section. You might think the `$s_bspguy_map_source` key could have been used here, but that doesn't transfer to squadmaker monsters.
  - triggers new spawn points and respawns all players

You'll almost surely need to do more ripenting before the maps work properly. For example, echoes has some spawn logic that relies on entities being in a specific position in the map. That doesn't work after the entire map is moved to a different position. So, you teleport to the void in some of those maps.

## Testing
To quickly test map transitions, trigger the level change entities directly in console:  
`sv_cheats 1; trigger bspguy_setup_<mapname>`  

## Special targets
The "bspguy_setup_" entities are triggered when the level transition is reached. Edit delays or add anything else you want there.

Special entities/targets found in the setup entities:
- `bspguy_npcs_<nextmap>` = trigger squadmakers in the next map
- `bspguy_spawns_<nextmap>` = enable spawn points in the next map
- `bspguy_autos_<nextmap>` = trigger whatever used to be a trigger_auto in the next map
- `bspguy_respawn_everyone` = does just that
- `bspguy_clean_<thismap>` = deletes spawns and monster_* entities in the map being transitioned from.

If this is too confusing or you'd rather do things your own way, then add the `-noripent` option when merging the maps. Then, only entity origins and model numbers will be changed.