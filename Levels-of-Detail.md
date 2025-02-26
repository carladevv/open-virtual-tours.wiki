> Level of Detail (LOD) is the principle of having lower-detail versions of models in memory and switching to them when the object is small/distant. This saves a lot of unneeded processing power at the cost of a moderate memory/disk size increase. - [Valve developer community](https://developer.valvesoftware.com/wiki/Level_of_detail)

# Manual LODs. 

![LODs](https://github.com/user-attachments/assets/28e46a3f-758f-4fcf-b439-b1cef22d7286)
Here is an example of 4 manually created LODs for the sample dataset of Open Virtual Tours, based on the original model ["Statue of a hunter"](https://sketchfab.com/3d-models/statue-of-a-hunter-f777e0a58bd84e7f945a9dd688eab27a) by 3dhdscan. These were created in Blender with the use of the "decimate" modifier, reducing the polycount of the model by first 75% and then 95%. The texture maps were also downsized by powers of 2, and in some cases completely omitted.

# Generated LODs

However, Open Virtual Tours also allows for the programmatic creation of LODs through the [gltf-transform](https://gltf-transform.dev/) library.

# Handling of LODs
![LODs handling diagram](https://github.com/user-attachments/assets/2f5f4c31-9b1e-4407-8123-376d00230524)

# Calculating camera distance

# Measuring efficiency