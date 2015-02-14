# Blender Formatting

**IMPORTANT: EVERY .BLEND MUST HAVE FILE -> EXTERNAL DATA -> AUTOMATICALLY PACK INTO .BLEND CHECKED OFF SO THAT EACH FILE HAS ALL THE TEXTURES, TEXT FILES ETC THAT WAY NO FILES ARE LOST** this makes for larger .blends but much less headaches down the road. 

First note, when I make an object (single mesh) in a Blender scene I try to add as many objects associated with it as possible but I make them SEPERATE meshes within the object so that can select a single vert from the seperate mesh and then press ctrl+L for linked to get just that part. This keeps your scene from having 500 seperate meshes, instead you have 50 meshes with 10 objects each. For example my periscope is made up of at least 8 cylinders, 5 cubes and a few other shapes but they are all seperate while still touching eachother and when you exit edit mode back into object mode, those 10+ objects are 1 object in the scene. Just my style/tip for organization. 

Second note: Any physical door (not a hatch but like a physical door like in a house should have a 1/4" gap at the bottom, a 1/8" gap at the top and a 1/8" gap opposite the hinged end. For ease of animation the origin should be on the hinged end on the edge towards the direction it opens. This way meshes wont clip each-other if there is small errors when placing stuff in Unity. 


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

## Other

Sizing: There is an included standard human mannequin in attack_center_control_room_compartment.blend that is in both sitting and standing positions. They can be used for sizing things. In the near future I'll export it as a seperate mesh that can be appended to any scene. For the time being just group the mannequin in that .blend (Ctrl+G) and then save it; Then in your .blend just append that group, easiest way to move meshes between files. 

Text file: Each .blend should have a text file with a general description of important things and anything you think other people should know about or things that need fixing, this saves us from having 500 notes and issues on github, only major issues should be on github. 

I will be updating the .blends as time permits to follow these rules
Last updated Feb 13th, 2015. 