# Blender Formatting

## Polygons

All quads as vertical/horizontal as possible without adding extra polys just to keep the lines perfectly straight or tris since everything will be triangulated in the end anyway. Please no n-Gons when you make a commit! Make a quick check! (Edit Mode -> Select -> Select Faces By Sides -> [F6] or [T]oolbar :: Greater than 4 will select all n-gons. 

## Naming

In a file such as xxxxxx_compartment.blend each object (Each mesh) should be named according to ** abbreviated compartment in regular case,**, then **precise location details in camel case** , then any **extra details in camel case. **

Examples:
* Atk_Ctr.Sonar_Room.sonarDoor
* Atk_Ctr.Sonar_Room.sonarDoorHandle
* Atk_Ctr.Sonar_Room.sonarDoor.pinUpPicture
* Torp_Rm.Torpedo_Room.torpedoTube1
* Torp_Rm.Torpedo_Room.torpedoTube1Door
* Torp_Rm.Torpedo_Room.torpedoTube1DoorLever

### **If in doubt use camelCase!**

I will be updating the .blends as time permits to follow these rules
Last updated Feb 13th, 2015. 