# Blender Formatting

## Polygons

All quads as vertical/horizontal as possible without adding extra polys just to keep the lines perfectly straight or tris since everything will be triangulated in the end anyway. **Please no n-Gons when you make a commit! Make a quick check! (Edit Mode -> Select -> Select Faces By Sides -> [F6] or [T]oolbar :: Greater than 4 will select all n-gons.** IF something is just a placeholder however and has NO chance of being used in the final game, then go to town use ngons go hi-poly who cares.

## Polygon Budget

Unity has a **65,000 vert per mesh limit**, thus each object in your scene can't exceed that. When ready for importing into Unity though the scene will be changed back to meter dimensions (Unitys units are meters) and then each object in the scene will be exported individually to be reconstructed in Unity. Go ahead and model hi-poly (not extreme poly) as long as it has the ability to be optomized to game level mid poly after. Aim for no more than **250,000 tris per compartment once optimized**, and ive found I can usually optomize meshes at least 3:1 so aim for about **750,000-1mil max tris per compartment**. Obviously the lower the better though. If it can be done low poly do it for the sake of performance and for the sake of making modelling easier. Its _easier to add complex texture details to a low poly mesh, then unwrapping a hi-poly mesh just to apply a basic texture._ When **beveling corners I work in multiples of 2 **(so either 2 divisions, 4,6,8, or 10. No more than 10 though. Having the ability to add edge loops in anywhere is nice, but not a necessity. Just try to remember **good topology practice makes you a better modeller. **

## Naming

In a file such as xxxxxx_compartment.blend each object (Each mesh) should be named according to ** abbreviated compartment in regular case,**, then **precise location details in camel case** , then any **extra details in camel case. **

Examples:
* Atk_Ctr.Sonar_Rm.sonarDoor
* Atk_Ctr.Sonar_Rm.sonarDoorHandle
* Atk_Ctr.Sonar_Rm.sonarDoor.pinUpPicture
* Ctrl_Rm.Radio_Rm.mainRadio.displayScreen
* Torp_Rm.Torpedo_Rm.torpedoTube1
* Torp_Rm.Torpedo_Rm.torpedoTube1Door
* Torp_Rm.Torpedo_Rm.torpedoTube1DoorLever

### **If in doubt use camelCase, and abbreviate where possible!**

I will be updating the .blends as time permits to follow these rules
Last updated Feb 13th, 2015. 