Convert DEM to STL using Blender. This was the only process I have found which works. Many open source DEM programs claim to have an "export STL" feature, but none that I tired worked. 

1. Download and install [Blender 2.83 LTS](https://www.blender.org/download/lts/)
2. Download and install, and enable the [Blender GIS Plugin](https://github.com/domlysz/BlenderGIS/releases). A tutorial on how to install and enable this plugin can be found [here](https://github.com/domlysz/BlenderGIS/wiki/Install-and-usage)
3. Go to GIS -> Import -> Georeferenced Raster

![](https://github.com/andrewvh4/Terrain_Maps/blob/master/Wiki%20Images/DEM%20Import.PNG)

4. Locate the DEM file. Select the mode **DEM raw data build [slow]**, with **step=2**. Click "Import georaster"

![](https://github.com/andrewvh4/Terrain_Maps/blob/master/Wiki%20Images/DEM%20Import%202.PNG)

5. The mesh will import at real-world scale (including altitude). In order to make this a solid, we have to add a base to the mesh. On the right hand panel, click "transform" and adjust the height of the mesh until it is just above the xy plane. This will take some trial and error. So long as you are within 1m it should be fine. If you lose the mesh or are having trouble zooming/scrolling, use **Shift+C** to re-center your camera.

![](https://github.com/andrewvh4/Terrain_Maps/blob/master/Wiki%20Images/DEM%20Lower.PNG)

6. Extrude the mesh along the z-axis by pressing "**Tab**" "**a**" "**e**" "**z**". Make sure the extrusion is at least taller than the highest point in the base mesh and **click** to set the extrude. Press "**Tab**" to go back to the normal view. If your geotiff contains null data, see below for a different method.

![](https://github.com/andrewvh4/Terrain_Maps/blob/master/Wiki%20Images/Extrude.PNG)

7. Add a new cube mesh

![](https://github.com/andrewvh4/Terrain_Maps/blob/master/Wiki%20Images/Add%20Cube.PNG)

8. Scale the cube mesh so that its base is at z=0, its top is within the extrude, and the edges are as close to the edges of the extrude as possible while still being contained by the extrude.

![](https://github.com/andrewvh4/Terrain_Maps/blob/master/Wiki%20Images/Scale.PNG)

9. Select the cube and add a "Boolean" modifier. Select the extruded body as the "Object" with the operation **Difference** and click "Apply"

![](https://github.com/andrewvh4/Terrain_Maps/blob/master/Wiki%20Images/Boolean%20Modifier.PNG)
![](https://github.com/andrewvh4/Terrain_Maps/blob/master/Wiki%20Images/Modifier.PNG)

10. Delete the extruded body. This should leave you with the cube with the terrain on top.

![](https://github.com/andrewvh4/Terrain_Maps/blob/master/Wiki%20Images/Finished.PNG)

11. Export this body by going to File -> Export -> Stl

If your geotiff contains null data, the georaster import from step 4 will create points which are -inf below the model. This will prevent you from properly extruding in step 6. In this case, press "**Tab**", move the camera along the z-axis, and click and drag to select all points. You may have to zoom in to select the points. Then extrude as normal ("**e**", "**z**", move and click, **tab**). You also will not be able to perform the boolean as in steps 7-9. Instead, follow the same process but instead create a negative mold from the top of the extrude, then create a positive mold on that. 