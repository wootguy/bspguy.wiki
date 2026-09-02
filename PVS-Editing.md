# 3D Skyboxes

When a leaf is made visible everywhere in the map, the entities inside it are always rendered by clients. This is useful for making things like 3D skyboxes. It's the same idea as an [info_overview_point](https://twhl.info/wiki/page/info_overview_point) in reverse mode.

1. Select the leaf(s) you want to make visible everywhere, then click `Copy as PVS`.
1. Use the box selection tool to select every leaf in the map, right click, then `Apply PVS` -> `Add`.
1. Verify by clicking on any leaf then selecting `Select PVS`. This will highlight all other leaves that are visible to the selected leaf.

<img width="800" height="577" alt="ezgif com-optimize(5)" src="https://github.com/user-attachments/assets/7b7e4e36-4fe3-466f-b42a-76156146a387" />

# Overview Point

An overview point is a leaf which can see every other leaf in the map. All entities in the map will be rendered to clients while inside this leaf.

1. Use the box selection tool to select every leaf in the map, right click, then `Copy as PVS`.
1. Select the leaf(s) you want to convert to an overview point, then `Apply PVS` -> `Replace`.
1. Verify by clicking on the overview leaf then selecting `Select PVS`. This will highlight all other leaves that are visible to the selected leaf.

<img width="800" height="577" alt="ezgif com-optimize(6)" src="https://github.com/user-attachments/assets/ec458f3b-0442-4935-a085-56b0910c689a" />

# VIS Recompilation

Running a BSP through the VIS compiler can fix missing faces and improve performance in maps that were compiled without VIS or with `-fast` VIS. Below is an example of a missing face caused by an old compiler bug.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/b0d217e6-9001-44bf-93c1-8115dabebe76" />

The VIS compiler requires a [Portal file](https://developer.valvesoftware.com/wiki/PRT). To generate one, select `File` -> `Export` -> `Leaf Portals (.prt)`. Save the file next to the BSP you're editing, then copy a VIS compiler to the same folder. Run the following command to compile:  

`hlvis.exe -full mapname.bsp`

I've tested this with VHLT and ZHLT. VHLT compiled successfully and was able to fix the missing face in the above example (c2a2b1). ZHLT fails with `MAX_PORTALS_ON_LEAF` or `too many points`.