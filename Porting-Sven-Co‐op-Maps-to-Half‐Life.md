# Introduction

The Sven Co-op engine is a slightly modified GoldSrc engine. The biggest difference is higher limits which, in theory, allow for much larger maps with more detail. In practice, mappers still hit the clipnodes limit before anything else, and that limit hasn't changed. Most SC 5.x maps don't have features that truly require the higher limits. In those cases you can run a few commands with bspguy and get them running in Half-Life.

This guide goes over the problems you'll face trying to run a modern Sven Co-op map in Half-Life, and the tools you have to solve them. Some of these tools also have use in map editing and merging.

For problems related to entities and gameplay, see [this guide](https://github.com/wootguy/SevenKewp/wiki/Common-Porting-Problems).

# Contents
- [Textures Too Big](#textures-too-big)
- [Bad Surface Extents](#bad-surface-extents)  
  - [Subdivide Faces](#subdivide-faces)
  - [Downscale Textures](#downscale-textures)
  - [Scale All Faces](#scale-all-faces)
  - [Selectively Scale Faces](#selectively-scale-faces)
- [AllocBlock Full](#allocblock-full)
  - [Downscaling Textures](#downscaling-textures)
  - [AllocBlock Reduction Tool](#allocblock-reduction-tool)
  - [Bake Lightmaps](#bake-lightmaps)
  - [Strip Light Styles](#strip-light-styles)
  - [Disable Light Bouncing](#disable-light-bouncing)
- [Too Many Models](#too-many-models)
  - [Deduplicate Models](#deduplicate-models)
  - [Merge Models](#merge-models)
- [Too Many World Leaves](#too-many-world-leaves)
  - [World Leaf Reduction](#world-leaf-reduction)
  - [Convert to Model](#convert-to-model)
- [Map Too Big](#map-too-big)
  - [Move Worldspawn](#move-worldspawn)
  - [Split and Merge (Basic)](#split-and-merge-basic)
  - [Split and Merge (Advanced)](#split-and-merge-advanced)
  - [Update Your Mod](#update-your-mod)
- [Broken Ladders](#broken-ladders)
- [Broken Lightmaps](#broken-lightmaps)
  - [RAD Preparation Tool](#rad-preparation-tool)
  - [Manual Color Grabbing](#manual-color-grabbing)
- [Example Workflow](#example-workflow)

# Textures Too Big

This applies to all visual assets in the game. Maps, models, sprites, and skyboxes. In Sven Co-op, the max resolution for textures is `1048576` pixels, which is `1024x1024` for square textures. In Half-Life, the max resolution is `262144` pixels, or `512x512` for square textures.

If you exceed the texture size limit, the Half-Life client crashes with no error message. Most often it's an MDL file. Delete every entity and try loading the map to test just the map textures. Also be sure the `worldleaves` limit is not overflowing, because that also causes crashes with no error message.

To resize invalid map textures, select `Tools` -> `Textures` -> `Downscale Invalid`. This will resize any textures that are too large down to the next power-of-2 size. If a large texture is stored in a WAD, it is first embedded into the BSP before being downscaled.

For a map series you may want to edit the WAD instead, but you will first need to downscale in bspguy to adjust the texture coordinates. You can unembed the texture later after downscaling the texture in the WAD.

# Bad Surface Extents

Surface Extents define the area of a face's lightmap. In Sven Co-op, lightmaps can be up to `64x64` pixels each. In Half-Life, only `16x16` pixels. This is why maps have broken lighting when you select the wrong engine for a Sven Co-op map. The editor is displaying lightmaps assuming a smaller max size.  

![image](https://github.com/user-attachments/assets/66b19407-af37-4a5d-8c56-822224831aaf)

Bad surface extents cannot be fixed blindly with an automated tool. You need to balance texture quality with polygon counts. After fixing the invalid faces, you will then need to run the map through a RAD compiler to generate valid lightmaps for Half-Life.

See below for solutions.

## Subdivide Faces

The easiest solution to fix this problem is to subdivide every invalid face. First set your `Engine` to `Half-Life`. Then, open `Tools` -> `Faces` -> `Fix Bad Surface Extents`. Enable `Subdivide` and set the Face Limit very high, then click `Apply Fixes`.

<img width="499" height="231" alt="image" src="https://github.com/user-attachments/assets/28c3100a-dca9-4906-a60c-aaa6a21c89cb" />

This will instantly fix every bad face, but at a great cost. Polygon counts will be much higher than before, and BSP data counts will skyrocket. In-game performance will be worse or borderline unplayable, and you may exceed an engine limit.

<img width="398" height="311" alt="image" src="https://github.com/user-attachments/assets/900d9fc7-8b0f-4c47-8683-5abec7c087e3" />

This is what happened when I tried to subdivide every bad face in crystal_mission_1b. I'm now at 194% the vertexes limit and the map cannot be saved anymore.

<img width="528" height="272" alt="image" src="https://github.com/user-attachments/assets/62164823-2e18-4b6e-82d9-5b9d282fb99f" />

Even if I switch to the `Sven Co-op` engine I can't save the map. No engine supports this many vertexes. Time to click `Undo` and try something else.

Here's an example where using the automatic Subdivide tool makes sense.

![image](https://github.com/user-attachments/assets/22db7913-f85a-4f9c-b31d-340b6b93a2b6)

On the left is the original map. On the right is after I subdivided the invalid faces. You can see there are significantly more polygons, but it's still only about 100 total in this area. That's nothing. Nobody is going to lag from that. If the wpoly count in-game is over 1000 then I will start to worry. To see the `wpoly` count, right click the FPS text in the top bar and enable `wpoly`.

<img width="158" height="91" alt="image" src="https://github.com/user-attachments/assets/206261bf-496d-414e-a288-7eb9ab6c8130" />

## Downscale Textures

<img width="493" height="223" alt="image" src="https://github.com/user-attachments/assets/da62b0c1-8431-49c1-ae97-5b442c9b4bda" />

This tool likely won't fix every bad face, but it can fix the vast majority of them. I most often start with this then selectively downscale and subdivide afterward.

In this example, I'm using crystal_mission_1b. I've clicked `Validate` and see that there are 4484 faces with bad extents. That's a lot. I wouldn't want to go through all of those manually. Let's look at the texture sizes. Sven mappers often use HD textures which, in my opinion, make the game look worse and less like Half-Life.

![image](https://github.com/user-attachments/assets/edf3a71d-d20f-4a89-80a8-bc9030887aad)

This texture is basically random noise colored grey. Does it really need to be HD to communicate that? Compare the left and right images. I downscaled it to 256x256 on the right. Can you notice a difference? It's hard to tell even when they're side-by-side.

Let's go a step further. 128x128.

![image](https://github.com/user-attachments/assets/92440646-9aa9-4a1a-999b-1416dd37ac24)

It's only now beginning to look out of place because it's sitting next to a similar 512x512 gravel texture. This is more consistent with what a Half-Life texture looks like though.

There are a lot of HD textures like this that I think can be downscaled without noticeably degrading quality. However, beware of textures with text in them:

![image](https://github.com/user-attachments/assets/f2a62f73-cc43-43c8-848b-8633fd01f331)

256x256 downscaling made this sign unreadable. Something like this will need to be downscaled individually. Click the texture dimensions to bring up the texture resize tool.

<img width="1128" height="552" alt="image" src="https://github.com/user-attachments/assets/0ebccf59-8716-4ab4-9f9f-097da66d25a3" />

Gaussian resampling looks much better than Nearest. The texture is now readable with some squinting. I clicked "Fix Bad Extents" to automatically size the texture to the largest it can be without bad extents.

Back to crystal_mission_1b. These are the number of "bad surface extents" faces after using each of the recommended downscale Size Limits (ignoring 16 because that's just too small):
- No downscaling: `4484 bad faces left`
- Downscale 224: `2764 bad faces left`
- Downscale 112: `1667 bad faces left`
- Downscale 48: `1159 bad faces left`

None of these completely solve the problem, but 224 and 112 greatly reduce it without sacrificing much quality. Open the `Extents` tab in the `Map Limits` widget to find the textures which have the most bad faces.

<img width="397" height="308" alt="image" src="https://github.com/user-attachments/assets/f52cb9b3-c3c4-48a3-89c7-c5cde240f744" />

The list is sorted by the subdivisions needed to fix all faces using the texture. You want to minimize this to keep wpoly down. If resizing doesn't drop this number to 0, but to around 100 or so, then I will often take the subdivide performance hit instead of downscaling any further. For textures like "black" which are a solid color, just `Scale until valid` those faces because 1000x scale will look the same as 1x.

Once you've got the bad faces down to about 1000 or so, it's much safer to subdivide. For a large map like this, you should hardly notice the increase in polycount. If the bad faces are concentrated in a single area then you will want to do some manual downscaling to keep wpoly down. In this case I didn't care too much because I considered this map doomed from the start. It's already got 1-3k wpoly in the big areas, so another 200 or so on top of that doesn't really matter. It'll be laggy even with a perfect port.

To summarize, downscale textures until the number of bad faces is manageable, then subdivide the rest. If any one area has too high of a wpoly count, undo the subdivde and downscale more textures. Try to find a balance between texture quality and polygon count, leaning toward the side of low polygon counts. "This map makes me lag" is a much worse problem than "these textures look bad". 

## Scale All Faces

<img width="492" height="218" alt="image" src="https://github.com/user-attachments/assets/54f868b6-401d-4b8a-8365-20e9268cea90" />

This is a lazy "just fix it" solution that usually ruins the map. All invalid faces will have their textures scaled up. Unlike subdividing, this does not increase poly counts nor cause overflows. The downside to this method is misalignment and lower apparent texture quality. An example:

![image](https://github.com/user-attachments/assets/d93126ef-3f89-4373-90be-01579dcc22a5)

Windows have been shifted out of existence, and fences reconstructed with rebar. Scaling up textures on something like the road makes sense because it looks about the same even when shifted. Besides that, this is a terrible result.

## Selectively Scale Faces

Here's an example where you might want to scale a face instead of subdividing it or downscaling the texture (sc_arctic_escape):

![image](https://github.com/user-attachments/assets/f8ffc134-d900-47af-b76d-e965757f3f4d)

I've rescaled the snow and rock textures from 1.0 to 2.2. By doing this, I've reduced the invalid face count from `596` to `143`. The other faces I might subdivide for a minor increase in poly count across different areas of the map.

It doesn't look bad in this case because the map is minimalistic and the positioning of terrain textures doesn't matter. I argue that it looks better because the tiling is less obvious and the lower detail better matches the low detail of the map geometry. If you want to keep the positioning and general look of the texture identical then you should choose to downscale the texture instead.

Remember that scale: `2.2`. This is a magic number that fixes any face with bad extents. Multiply whatever the scale is now by 2.2 and you will fix the face. The reason for this is that Sven Co-op compilers subdivide faces larger than 528, which is 2.2x the Half-Life default of 240.

# AllocBlock Full

An AllocBlock is a chunk of space used to store lightmaps. It's not easily calculated because the lightmap generation code for GoldSrc is private. You can get a rough idea of how much space is used in the Map Limits widget. Sometimes you will see it overflowing when it's actually fine, or not overflowing when you get an error in-game. I don't know how valve implemented their lightmap atlases.

"AllocBlock Full" is an error that Sven Co-op has solved by increasing the limit 16x (something else will overflow first). In Half-Life, this is almost as annoying as clipnodes. The solution is the same as fixing faces with bad surface extents. You need to scale faces or downscale textures to reduce lightmap sizes.

## Downscaling Textures

Go to the AllocBlock tab in the Map Limits widget to see which textures are consuming the most AllocBlocks. In this example I'm looking at sc_castlevania:

![image](https://github.com/user-attachments/assets/2dbf1cd4-5f3c-4de6-b92e-1a2633ab5c58)

Double click a texture name to focus the camera on a face using it.

![image](https://github.com/user-attachments/assets/abb36845-eb50-412a-8692-ff5c0fb155a8)

It's my lucky day. The first texture is one I think is too HD for Half-Life anyway. The second is one of those random noise textures that looks about the same at any size. Downscaling these saved me about 14 AllocBlock.

If the downscale option is greyed out, click the "Embedded" checkbox in the Face Editor widget. Only embedded textures can be downscaled.

## AllocBlock Reduction Tool

Select `Tools` -> `Faces` -> `AllocBlock Reduction`. This will scale up textures on entities like trigger_once, which sometimes take up lightmap space despite being invisible. Extra light styles on invisible and full-bright entities will also be stripped. There often aren't many of these so it doesn't reduce AllocBlocks much at all, but it's a one-click fix with no downsides.

## Bake Lightmaps
Each face can have up to 4 lightmaps. The first layer is always allocated, but you can delete the other 3 to reduce AllocBlock.

<img width="1280" height="478" alt="image" src="https://github.com/user-attachments/assets/a3a33d93-9d1e-4bce-bd06-96895983cce5" />

In this map (c1a0), there is a red light that turns on when the alarm is activated. You can toggle this lightmap layer in the `View` menu. Each layer is linked to a light entity by its style number. You can see that number in the `Lightmaps` tab of the `Face Editor` when selecting one of the red tinted faces.

<img width="1280" height="478" alt="image" src="https://github.com/user-attachments/assets/3ddcd5cf-8996-47c9-a956-57ed059b678d" />  

On the left, you can see the style number of this face's 2nd lightmap layer is 32. On the right are the keyvalues of the red light in this room. The light's `style` keyvalue is set to 32. So, this light controls the `Style 32` lightmap for the selected face.

<img width="1280" height="478" alt="image" src="https://github.com/user-attachments/assets/1aaa4639-c6c0-4895-90c3-c435ec493cae" />  

Selecting all `Style 32` faces will show you how many faces are affected by this light. In this case, the entire room and some of the hallway is affected. It's a lot, but not enough for 1 AllocBlock.

<img width="1280" height="478" alt="image" src="https://github.com/user-attachments/assets/e573745a-0340-4d6e-9275-d5b60bf3ee7f" />  

Baking lightmaps for this style will combine them into the 1st lightmap layer. The light will lose its ability to toggle/flicker/fade/etc. in exchange for reduced AllocBlock. If you want the red light to be permanently off instead of on, then choose `Delete` instead of `Bake`.

## Strip Light Styles

Light styles are sometimes wasted on entities that are full-bright or invisible.

<img width="1280" height="478" alt="image" src="https://github.com/user-attachments/assets/02c41574-a7ce-4410-82b0-3e5e348308e1" />

This trigger entity has a lightmap for the toggled light in this room. A waste of space because the entity is invisible. Select `BSP Model` -> `Strip Light Styles` to delete those extra lightmaps. The `AllocbBock Reduction` tool would have handled this entity automatically, but there may be cases where it doesn't know that an entity is invisible.

Entities that use the `Additive`, `Texture`, or `Color` render modes can also be stripped with no side effects. Those render modes are always full brightness.

## Disable Light Bouncing
Run the map through a RAD compiler with `-bounce 0`. No light bouncing means fewer faces are affected by styled lights. This will likely make lighting look worse. See the [Broken Lightmaps](#broken-lightmaps) section for info on how to prepare the map for RAD recompilation.

# Too Many Models

The maximum number of models in Half-Life is 512. This limit is shared between BSP models, MDL files, and SPR files. In Sven Co-op, the limit 8192. Before this limit was raised, mappers often had to combine similar BSP models to keep the model count down. With the Sven Co-op engine, you can get away with things like this:

![image](https://github.com/user-attachments/assets/2aeadde2-4559-4fac-a8d5-b08ddf6d8cd2)

Each handrail and post is its own func_wall entity. Details like this have raised the map's model count to 1065. For Half-Life, you want to get that down to about 400 max, so there is room to precache MDL and SPR files.

## Deduplicate Models

This is the easiest solution. Select `Tools` -> `Deduplicate Models`. This will scan for BSP models that look exactly the same, and update the map entities to use only one model from a set of duplicated models. This effectively lowers the model count and allows more game MDL and SPR files to be precached.

If there are more than 512 BSP models in the map, including ones that are no longer referenced, run `Tools` -> `Delete BSP Data` -> `Clean` to delete unused the BSP models as well. Otherwise the game will crash while parsing the BSP. This is not done automatically in case you want to make a ripent-only edit (doesn't require players to delete their version of the map).

There is a drawback to using this command. Entities that share the same model will have the same lighting and decals applied to them. Shooting one them will create a bullet hole on all of those entities simultaneously. Without unique lightmaps, some entities may appear too bright or too dark. Here's an example (sc_darknebula):

![image](https://github.com/user-attachments/assets/0ed894ee-1f16-4a63-af3c-9757fce231d2)

The right image is after I've deduplicated models. The glowing whiteboard was used in an entity somewhere else in a brighter room. Now that it's sharing the same model with that entity, it looks too bright. To prevent that from happening, `Hide` the entity before doing `Deduplicate Models`, then `Unhide all` afterward. Hidden models are skipped during deduplication.

In most cases I skip using this tool and deduplicate models manually using the entity context menus. Too often the lightmaps are messed up, and it isn't able to capture everything that can be deduped.

<img width="766" height="349" alt="image" src="https://github.com/user-attachments/assets/c10176bc-8131-4b77-86c4-e6538468c717" />

Things like this are pretty common. A light fixture copy-pasted all over the map. The automatic tool may miss these if they get subdivided slightly differently by the BSP compiler, or if they have tiny texture shifts that don't matter.

Use `Select Shared` if you forget which ones you deduped. You don't want to later merge these entities because that will increase the model count.

## Merge Models

Deduplication isn't always enough. Sometimes there are lots of func_wall entities that share a small area, but they aren't duplicates of each other. In this case, the models should be merged to form a larger model. 

Take sc_propanic for example. It's a huge map that was designed before limits were raised.

![image](https://github.com/user-attachments/assets/9156b2fe-cbf5-4ba6-9b0a-be55b46656e5)

These func_illusionary entities were all tied together to avoid overflowing the models limit. This is what has to be done for more recent Sven Co-op maps to get them running in Half-Life.

To merge models, select some entities then choose the `BSP Model -> Merge` context option.

<img width="1119" height="402" alt="image" src="https://github.com/user-attachments/assets/00cab4d3-142c-47a4-aaf2-5adde7e16be2" />

This will replace the selected entities with a new one that uses the merged model. Often times you'll see this warning when the entities are close together.

<img width="360" height="173" alt="image" src="https://github.com/user-attachments/assets/03b18e94-f3f7-4136-99e2-1020dabb26e9" />

Whether or not this is safe depends on what you're merging. Check out the clipnodes for what I'm trying to merge.

<img width="589" height="306" alt="image" src="https://github.com/user-attachments/assets/8478e232-7f66-4556-9336-fdb79326a44c" />

They're simple boxes that overlap each other a bit. To know if this is a safe merge, you need to understand how the merger works. It's job is to find a set of 3D planes that can separate each of the entities from each other. Each entity must be completely on one side of the separating plane. To separate these rails, a plane needs to be placed between them. That means the ends of these hulls will be chopped off in the final model.

<img width="616" height="261" alt="image" src="https://github.com/user-attachments/assets/70920f64-272c-4f0d-95d9-d40daefcdde6" />

In this case that's fine, the resulting hulls look no different than before the merge. The overlapping section wasn't needed and the overall collision box is unchanged. Here's an example of what wouldn't work.

<img width="799" height="428" alt="image" src="https://github.com/user-attachments/assets/c19d9d4e-e2eb-4e6d-8e2b-e0a3c45e2367" />

They're still overlapping like before, except that one rail is shifted out of alignment. This creates a new collidable surface that must not be chopped off or else collision will be broken. Here's what happens when I try to merge them anyway.

<img width="1212" height="458" alt="image" src="https://github.com/user-attachments/assets/c91ae3b1-20fb-4bbc-b003-7d9283dfa2c3" />

It looks mostly correct, but you can see how the separating plane chopped these hulls across the length of the rails. The result is that the hulls are now too small on one side, so you will clip into it a bit if you run against them in-game.

It's not always easy to predict if the hulls will be broken after merging. What I usually do is turn on HULL 3 clipnode visibility and then just don't merge anything that overlaps. If you hide the worldspawn entity then you can clearly see everything that can be merged.

<img width="697" height="387" alt="image" src="https://github.com/user-attachments/assets/1bdd50c9-62f9-48d4-8598-363c21a79049" />

Not just anything can be merged though. Only func_illusionary and func_wall are totally safe. I start with func_illusionary because it doesn't use clipnodes and so I can ignore every "Confirm Merge" warning without a second thought. This is made easy by hiding every entity that isn't a func_illusionary. To do that, invert the filter for func_illusionary in the Entity Report widget, then press Ctrl+A to select all, then select `Hide`.

<img width="343" height="432" alt="image" src="https://github.com/user-attachments/assets/9441a57a-6af1-41cb-8263-86eedbd0f243" />
<img width="658" height="389" alt="image" src="https://github.com/user-attachments/assets/04b7dc5c-de47-4d54-9d4b-352624b4b320" />

Now get busy. You might have to merge a few hundred of these to get the model count down far enough. Try not to create merged models that are too big. After a certain size, they become visible everywhere in the map and reduce performance.

After you run out of obvious func_illusionary merges, move on to func_wall. If you run out of those too, try func_illusionary again but allow yourself to make even bigger merged models. If you're lucky there may be some func_wall_toggle or func_breakable entities that can be merged without side effects, but you need to know how the entities are connected to be sure.

Don't worry about `trigger_` entities if you're porting a map for Half-Life Co-op. Triggers are entirely server-sided and don't contribute toward the 512 client model limit. This means the model count may actually be much lower than what you see in the Map Limits widget, once you test the map.

If you see a cluster of func_wall entities that just barely overlap, merge them in multiple groups so you don't break collision.

<img width="650" height="200" alt="image" src="https://github.com/user-attachments/assets/ed380041-df5d-44ab-a62b-a5b9165675c0" />

Something like that. Then you don't have to think or inspect the hulls to see if they're broken. No time to think when you have 500 models to merge.

*an hour passes...*

<img width="515" height="344" alt="image" src="https://github.com/user-attachments/assets/1e7707eb-fd25-448d-b95e-93877c25af85" />

Suddenly you notice this poor model you butchered some time ago. You try to undo, but the history doesn't go back far enough. Don't worry, you can recover the original models with BSP model copy tool. Open the original unedited map and copy the models, then paste over the one you broke.

<img width="495" height="296" alt="image" src="https://github.com/user-attachments/assets/4c0a318a-4724-4cc0-80c9-4392235b743f" />
<img width="484" height="199" alt="image" src="https://github.com/user-attachments/assets/9efe823a-a378-481d-9751-7a82d8c9a42c" />

This tool can transfer models between bspguy windows. No need to start over.

When you test the map in Half-Life Co-op, look for this log message when the map loads:  
`Precache stats: 502 cl models (111 MDL/SPR, 391 BSP), 574 sv models (cl+72 BSP), 499 sounds, 74 generic, 18 events`  
The important bit is the `cl models` count. This is the client-side model count and must be under 510. If not, some entities will be invisible. The `sv models` count is server-side and is allowed to be much higher (8192 by default).

# Too Many World Leaves
A [bug in the engine](https://github.com/ValveSoftware/halflife/issues/3843#issuecomment-2814383140) is causing crashes in maps that have too many world leaves. This limits the world model to 8192 leaves in Half-Life. Few maps are detailed enough to exceed this limit, but when it does happen, the game crashes with no error message. Worse, it's an inconsistent crash that may only affect Windows/Linux/steam_legacy clients, but not all of them at once. The 32768 leaf limit shown in the map limits widget applies to entity leaves only. Leaves used by entities don't matter because they aren't used for visibility tests. 

Below are tools to reduce world leaves in maps that have too many.

## World Leaf Reduction
This is a one-click fix that reduces world leaf count by about 30%. The only drawback is the increased leaf size for the merged leaves. This means you will see more leaves on average, which in theory should reduce performance. 

In my observation, the massive reduction in leaf count balances that out. Iterating thousands of fewer leaves saves time comparable to drawing a hundred or so polygons. More testing is needed to confirm that, but my FPS increased on crossedpaths1 in the polygon heavy areas.

If you're curious, you can open the Leaf Graph widget to see which leaves were merged. This graph is probably only useful for programmers but it also helps with understanding how BSP trees work. Leaves selected in the 3D view will light up here. In the 3D view, merged leaves appear as multiple convex volumes which can't be selected individually.  
<img width="1026" height="564" alt="image" src="https://github.com/user-attachments/assets/abb6e374-18c4-42ec-adc3-bb5489eea8d4" />  
Grey = Node  
Green = Empty leaf  
Red = Solid leaf  
Blue = Merged empty leaf

## Convert To Model
This tool merges the selected leaves and moves them to a new solid BSP model. The new model is then attached to a func_illusionary entity which overlaps the original faces.

This reduces world leaf count, but has these drawbacks:
- Decals won't work on affected faces (bullet holes, player sprays, ...).
- Performance is reduced due to merged faces being visible from more areas.
- Performance is reduced inside the merged leaf area due to its combined PVS.
- Performance is reduced globally if the new model is so big that it is never culled.

Best used in unreachable areas, or nooks and crannies where players are unlikely to shoot. Here's an example of when to use it.

<img width="623" height="567" alt="image" src="https://github.com/user-attachments/assets/18e6981d-78b3-47cf-b6d7-712dcdbec4e2" />

These light fixtures are world brushes, not entities. They are rounded and complex, and so take up a ton of leaf slots. To convert these to a func_illusionary, you first need to isolate the leaves which mark the faces on these lights.

First, select each unique texture on these lights. You only need one face selected per texture. The bulbs in each of these lights aren't connected, so you need to select a face on each bulb, too. Then you can use `Select connected texture` to select the rest of the light.

<img width="1063" height="635" alt="image" src="https://github.com/user-attachments/assets/0fe38c58-4d82-47f0-bbdf-7a37c1f231ff" />  
<img width="729" height="664" alt="image" src="https://github.com/user-attachments/assets/dfef2e99-7607-4cec-be95-0f9efa88c5f3" />

With all faces on the lights selected, you can now select the leaves linked to these faces with `Select -> leaves`

<img width="1035" height="603" alt="image" src="https://github.com/user-attachments/assets/484e51dd-cbc9-484e-b160-712f89870227" />  
<img width="1278" height="808" alt="image" src="https://github.com/user-attachments/assets/fea34a2d-ef66-4601-97f0-ea14247afb32" />

These are all the leaves that mark the faces you selected. They also mark some other nearby faces because leaves define a convex 3D area of faces, not any single face or flat plane of faces. If you go back to face selection mode you'll see clearly which other faces were marked.

<img width="983" height="707" alt="image" src="https://github.com/user-attachments/assets/568c6a78-04a7-4547-9c0f-2bda0520095e" />

It's an awkward set of faces but they are small enough that it won't create a giant model that's visible everywhere in the map (something you should be careful of). Go ahead and convert the selected leaves to a model.

<img width="707" height="415" alt="image" src="https://github.com/user-attachments/assets/e16a9846-eb01-413f-b95c-643635280f10" />  
<img width="1189" height="684" alt="image" src="https://github.com/user-attachments/assets/b759e7e4-5072-4640-9fcf-e7241d9627ff" />

This reduced the world leaf count by nearly 200.

Here's an example of when not to use this tool.

<img width="787" height="434" alt="image" src="https://github.com/user-attachments/assets/16ccd2ed-12dd-4ddc-b2eb-159364acd64a" />

This table was created as a func_detail. I can tell because it's touching the floor without splitting the faces it touches. Seems like the perfect candidate to convert to an entity model, right? That's what I would be doing if I had the RMF.

First get the table selected. You can take a shortcut by hiding the floor, selecting a single face on the table, then doing `Select connected`.

<img width="620" height="405" alt="image" src="https://github.com/user-attachments/assets/e5533cd5-8bdd-4d35-b1e7-a79c10c9c938" />  
<img width="647" height="378" alt="image" src="https://github.com/user-attachments/assets/7eb07911-9a96-481d-8077-da9291863e29" />  
<img width="424" height="251" alt="image" src="https://github.com/user-attachments/assets/a9c9129d-9d1e-4f06-a663-42fa5c3cc598" />  

Now try selecting the leaves for these faces.

<img width="690" height="356" alt="image" src="https://github.com/user-attachments/assets/15a68b43-1afc-47e1-9042-52107901ef1f" />  
<img width="1049" height="662" alt="image" src="https://github.com/user-attachments/assets/2cd77836-2a44-4c75-a79a-672519cd4e47" />

Half the room is now selected. Not good. This will probably be visible from too many areas. Also, having decals broken on the floor and walls will be noticeable as players are likely to shoot here. 

One more thing we can try. A strict leaf selection. That will select leaves that mark the selected faces only, nothing more. Some faces may be deselected to accomplish this. Follow the same process as before, except select `Leaves (strict)` instead of `Leaves`.

<img width="750" height="371" alt="image" src="https://github.com/user-attachments/assets/8a1bd152-1a58-47bf-b482-7b7f6c136369" />  
<img width="729" height="559" alt="image" src="https://github.com/user-attachments/assets/a2d8ceb1-e2ba-4bc0-bab5-853d992d3370" />

6 leaves. Why bother. It looked like this would be the perfect candidate but the tool is better used elsewhere. In general, the tool works best in tight spaces like a tunnel or manhole. Think of the leaf selector as an explosion. It wants to splatter your selection all over the nearby walls and floors. If your selection is in a tight space, like the ladder below, then that explosion doesn't go very far.

<img width="874" height="575" alt="image" src="https://github.com/user-attachments/assets/2456e80a-7479-474e-a186-767585d1db64" />

<img width="815" height="512" alt="image" src="https://github.com/user-attachments/assets/0bc9f003-b06c-4c32-804c-06e259a54522" />

And that's what the leaf selection ended up with. Converting that to a model saved 185 world leaves.

If you get something that is pretty close to what you want, but a bit too many leaves are selected, then click on the leaves you don't want before converting to a model. You can probably restrict the selection yourself better than the automated selector can. The goal is to keep the bounding box of the selected faces small. The size of the leaf volumes doesn't matter. I don't know exactly how big a model can be before it becomes visible everywhere, I'd guess about 1-2k units wide.

# Map Too Big

Sven Co-op has increased the max world size from +/-4046 to +/-32768. Technically the new size is +/-131072 but the game breaks down at that distance. If not for the clipnode limit, this would be the most difficult problem to solve. Mappers tend to keep building and building until the compiler tells them to stop. Unless the map is designed very simply, the clipnode limit will overflow long before the +/-32k grid is full.

Below are solutions to fitting Sven Co-op maps inside the smaller Half-Life limits.

## Move Worldspawn
In many cases this is what I see. A map is built using the upgraded limits, but it fits entirely inside a +/-4096 box. It's just placed in such a way that it doesn't run in HL as is. The fix for this is simple:
1. Select worldspawn.
1. Enable world boundary rendering with `View` -> `Map Boundaries`.
1. Open the Transform widget.
1. Move worldspawn until it fits inside the green box.
1. Click `Apply BSP Move`.

![image](https://github.com/user-attachments/assets/ae642998-0473-4550-a152-aa3e04f0cf09)

It is very important that you click `Apply BSP Move`. Bad things happen when the worldspawn entity has a non-zero origin.

## Split and Merge (Basic)
In this case, the map is larger than a +/-4096 box can contain, but it is composed of several enclosed areas connected with teleports. Mappers rarely fill up the vertical space of the mapping grid, so you can usually split and stack the disconnected areas to fit inside the cube. An example:

![image](https://github.com/user-attachments/assets/a69115f5-2ff4-42d0-8ff4-c10779a1565d)

This map (mogul) is entirely out of bounds. I've tried shifting it inside of the green cube but it's not even close to fitting inside.

The good news is that the individual areas in this map can fit inside the cube by themselves, and all of them combined don't use more than 8192 units of vertical space. Here's how to split and merge the map to fit.

### Isolate each area into its own BSP file

Follow these steps for each enclosed area:
1. Move it inside the green box.
1. Use `Tools` -> `Delete BSP Data` -> `OOB __ Axis` to delete the other areas.
1. `File` -> `Save a Copy As...` and choose a unique name.
1. `File` -> `Reload` to get the original map back.
1. Repeat for the other areas.

![ezgif com-optimize(1)](https://github.com/user-attachments/assets/d5865707-0d5f-4bbb-a3f5-9a0c20405236)

### Merge the isolated areas back together

Merging multiple maps together is fastest using the CLI. You could use the `File` -> `Merge` option too but it can only merge 2 maps at a time (as of v5) and may not pack as tightly.

I named each of the 4 areas of mogul `a.bsp`, `b.bsp`, `c.bsp`, and `d.bsp`. The command I ran to merge them is:  
`bspguy merge mogul_hl -maps "a,b,c,d" -hl -noscript -noripent`

`-hl` was added for the smaller world size of `+/-4096`. `-noscript -noripent` were added because I don't want bspguy to treat these BSPs as separate maps and try to adjust entity logic. It's the same map just split into pieces. Here's the result:

![image](https://github.com/user-attachments/assets/6e6fa3a0-2071-484d-8245-6f88c02f36c4)

A perfect fit.

## Split and Merge (Advanced)

This is the same process as with disconnected areas, except that you need to break up large areas and reconnect them with teleports.

Take bts_rc for example. The map doesn't use much vertical space, so it will fit in the cube if split and merged. However, the main area is too big on its own. A good split point needs to be found where you can place a relative teleport.

![image](https://github.com/user-attachments/assets/3cb3b483-b25d-4355-965f-21b582f64991)

This looks like a good place to split. It's a hallway somewhat near the mid-point of the map that bisects the main area. It doesn't look like much action takes place there either. With some luck, players won't even notice they've been teleported.

Here's what each side looks like after isolating with `Tools` -> `Delete BSP Data` -> `OOB __ Axis`:

![image](https://github.com/user-attachments/assets/10431547-8d80-4e16-a0c9-aab0e0803678)

It shouldn't be split exactly in the middle of the hallway because then you will see the void when approaching the teleport (which has yet to be placed). You want to keep some faces around the corners too. There are some duplicated floating parts that should be removed with the `Cull Box` tool, but this gives you the general idea.

From here the process is the same as previous section. After you've merged the maps, place a relative teleport to connect the 2 halves. [Click here](https://github.com/wootguy/bspguy/wiki/Seamless-transitions-in-merged-maps) for a tutorial.

## Update Your Mod

A few maps have areas that are too big and and can't be split without significant drawbacks. Look at snd.bsp

![image](https://github.com/user-attachments/assets/ed76badb-632d-45d3-a25a-c4104e080be6)

There's no way I'm trying to split this one up. It doesn't use much vertical space, but the map is one giant area with no obvious splitting points. I would have to make relative teleports that stretch across the entire +/-4096 world boundary. Technically doable, but that would be a jarring effect to see in-game. Apaches and grunts would be popping in and out of existence regularly. A better option is to update your mod to support large maps like this.

Supporting larger maps in a Half-Life mod isn't difficult but it is a big job and requires a custom client. After you increase the limits of origins in `delta.lst` you need to replace all of the default NetworkMessage effects with custom ones that can use larger values for world coordinates (things like `SVC_SOUND` and `SVC_TEMPENTITY`).


# Broken Ladders

If a func_ladder has a non-zero origin attached to it, you're gonna have a bad time. Assuming you don't crash instantly on contact, you will be launched backward at warp speed and probably die from fall damage.

The fix is easy. Duplicate the ladder's BSP model and move its `Origin` to `0 0 0` with the Transformation widget (set `Target` to `Origin`). This can also be done with `Tools` -> `Zero Entity Origins`. This tool automatically zeroes origins on problematic entities (func_ladder, func_water, func_mortarfield).

This problem generally only happens in merged Sven Co-op maps (my fault). Ladders don't usually have Origin brushes attached unless they are very far from the map origin. In that case an origin brush prevents [horrible prediction issues](https://www.youtube.com/watch?v=5dT3V-R-l3E).

# Broken Lightmaps

Lightmaps break any time you scale faces, subdivide faces, or downscale textures. To fix the lightmaps, you need to run the map through a RAD compiler to regenerate them. The process is usually as simple as copying `hlrad.exe` and `lights.rad` to the same folder as the map, then running this command:

`hlrad.exe -estimate -nobleedfix -bounce 3 -extra mapname.bsp`

Use the `RAD Preparation` tool to generate a `mapname.wa_` file for you. VHLT requires either a `.wa_` file or the `-notextures` flag to compile. `-nobleedfix` fixes choppy lighting if faces were subdivided. The other options make the lighting look smoother and more natural (`-bounce 3` and `-extra`). Use `-fast` instead of `-extra` for fast compiles with low quality lighting.

There are many other RAD settings that affect light colors and brightness. In my experience, the default settings often get you close enough to the original lighting, but you might want to experiment. I've used `-minlight` and `-ambient` in my own maps to brighten up dark areas. I also know a mapper who uses `-bounce 1` for sharper lighting. `-scale` and `-gamma` could be used to change the overall brightness of the map. Other settings I don't think would be be touched often.

Some options are unique to vluzacn's compile tools ([VHLT](https://developer.valvesoftware.com/wiki/VHLT)). The Sven Co-op compilers ([SCHLT](https://developer.valvesoftware.com/wiki/SCHLT)) are based on VHLT.

### Missing Texture Lights

If map got darker or pitch-black in some areas after recompilation, that likely means the map is missing custom texture light definitions. Here's a map (bmsl) that uses custom texture lights:

<img width="1280" height="478" alt="image" src="https://github.com/user-attachments/assets/5156f483-6c81-423a-9c16-2bb41da8484b" />

When recompiled with the default `lights.rad`, this red vent becomes pitch black. See below for fixes.

## RAD Preparation Tool

This tool knows the default texlight values used in many maps, and can find custom texlights by analyzing lightmaps.

<img width="1280" height="478" alt="image" src="https://github.com/user-attachments/assets/12e7b328-83ce-4a0e-b418-2ee26cb54afe" />

`Add default` will check if the map uses texlights defined in the `lights.rad` file shipped with Hammer. If there are matches, the light values should be correct.

`Estimate` should find everything else. The brightness value of every texlight will be set to 8000 which is likely wrong, but the color values should be accurate. This sometimes misses texlights, and you'll often get false positives for textures that are only used once on an evenly lit surface. False positives should be obvious because the texture names won't start with a `~` or `+`. There's no naming requirement for texlights though, so check to be sure. Use the texture tool to find textures by name and inspect them yourself.

`Add Custom` is similar to `Add default`. The difference is you need to supply a `lights.rad` file of your own. When I'm porting a map series, I'll write every custom texlight I encounter into a file so I don't have to figure them out again in the next map. Clicking `Add custom` after `Estimate` will overwrite the estimated values with your own.

<img width="1280" height="478" alt="image" src="https://github.com/user-attachments/assets/c4fb3fbb-5339-4995-a831-1f46a4a9775f" />

In the above image, I tried two methods to find texlights for this map. On the left, I used `Add default`. It found a lot of lights, but not the `~SPOTRED` texlight used in this vent. In the right image, I used `Estimate`. That was able to find the `~SPOTRED` texlight, but I'll need to tweak the `8000` brightness to match the original map. If you need to use multiple options, use `Estimate` first. `Add default` or `Add custom` will overwrite the bad brightness values from `Estimate`

To finish configuring texlights, click Prepare. This does a number of things to get the map ready for RAD compilation with VHLT:
1. Adds an `info_texlights` entity to the map. This is simpler to use than a `lights.rad` file.
1. Converts `light` and `light_spot` entities to `light_surface`, if that's what they were originally.
1. Deletes embedded RAD textures (fixes `Malformed face` compile errors when these are invalid).
1. Duplicates shared texlight models (deduplicated models can't emit light). You may need to deduplicate models again when this happens.
1. Generates a `mapname.wa_` file for compiling RAD without the `-notextures` option.
1. Saves the map

After that's done, you can run the map through the RAD compiler. Copy the compiler to the same folder as the map then run a command like this:  
`hlrad.exe -estimate -nobleedfix -bounce 3 -extra mapname.bsp`  
Compare your recompiled map to the original and tweak the texlight values as needed.

## Manual Color Grabbing

If `Estimate` isn't able to find a texlight, you'll have to define it yourself.

1. Find the texture emitting light (`~spotred` in this case).
1. Switch to the `Lightmaps` tab to see the lightmap colors.
1. Take a screenshot and use the eyedropper tool in paint.net or something to get an RGB value for the light.

<img width="1348" height="580" alt="image" src="https://github.com/user-attachments/assets/9132d231-8dd4-4b09-a619-5c6dbfbd0307" />

The color of this light is `188 15 19`, so add the following line to `lights.rad` or the `RAD Preparation` tool:  
`~spotred    188 15 19 1000`  
The brightness value `1000` is just a guess. Add or remove zeros until the brightness matches the original map.

# Example Workflow

Now that you understand how to solve all these problems in depth. Here's a workflow I follow to port a map that has every possible problem.

1. [Move the world](#move-worldspawn) or [split+merge](#split-and-merge-basic) if it doesn't fit in the +/-4k box.
1. `Tools` -> `Textures` -> `Downscale Invalid`
1. `Tools` -> `Scale Invisible Faces`
1. `Tools` -> `Zero Entity Origins`
1. `Tools` -> `Deduplicate Models`
1. `Tools` -> `Fix Bad Extents` -> `Downscale 256x256`
1. `Tools` -> `Fix Bad Extents` -> `Subdivide`
1. `Tools` -> `RAD Preparation` -> `Estimate` -> `Prepare`
1. `hlrad.exe -estimate -nobleedfix -bounce 3 -extra mapname.bsp`
1. Test

This process is most likely to fail at the subdivision step. wpoly may be too high or some limit may be overflowing. In that case I will undo the subdivide and selectively scale/downscale and try again.

I use [other programs](https://github.com/wootguy/SevenKewp/blob/master/scripts/convert_map.py) for converting invalid MDL, SPR, TGA, and audio files.