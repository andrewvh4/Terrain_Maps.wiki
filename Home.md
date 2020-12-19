Welcome to the Terrain_Maps wiki!

This wiki will walk through the steps on how to create an .stl relief from terrain data.

The first step is to identify your target resolution. 
* >10m US; >30m worldwide: At this resolution, there are many online tools which can generate STL files for you. I find [Touch Terrain](https://touchterrain.geol.iastate.edu/) easiest to work with and would highly recommend it generate simple low-resolution reliefs. I used Touch Terrain to generate the reliefs for Philmont and Rocky Mountain National Park as those covered a large enough area that the 10m resolution was finer than what my printer could produce. I would still recommend adding your own base to these reliefs. 
* >1m US: The USGS provides >1m resolution DEM data for various locations. Utilizing this data requires you to clip DEM Extent, convert DEM to STL, and Add Base to STL
* >1m US: The USGS provides >1m resolution DEM data for various locations. Utilizing this data requires you to clip DEM Extent, convert DEM to STL, and Add Base to STL
* 1m US: The USGS provides <1m resolution LiDAR data for various locations. Utilizing this data requires you to convert LAZ to LAS, Convert LAS to DEM, Clip DEM Extent, Convert DEM to STL, and Add Base to STL

See Downloading Terrain Data for more information.