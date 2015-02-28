###This page will be added to as the meshes get more complex so that there is continuity and parts can be switched in an out of different compartments. This will allow us to kitbash lots. For more details see "Mesh Model Formatting (Naming rules, finding hidden N gons & More)" on the wiki.

# General Formatting
- AFT means after (rear) and FWD means forward (front). **Port is +X and starboard is -X** (in the compartments anyway). **AFT is +Y and FWD is -Y.** _This may change_ as they should be rotated so forward is positive and after is negative but will probly be changed at a late stage by simply rotating an entire .blend files meshes. 
- Any beveling should be done with segments in powers of two and not to exceed 10 unless absolutely needed. I usually do 4 or 6 segments. I find the stock style with a value of 0.01 to be good for most things human size, but not all obviously. 
- Cylinders can be 32 or 16 segments preferably 16 if they are a direct part of a mesh but 32 if they are seperated from the main mesh (IE selecting a vert and pressing the 'linked' hotkey wont select the rest of the mesh since its not connected) or if it is its own mesh is just fine since it can always be un-subdivided down to 16, 12, 24, etc. as needed for lower poly counts/LOD's.
- When in doubt, use more polys then you think is needed. I believe its easier to remove detail then to add it. This might change, so just use common sense. Something a player will be directly interacting with up close should have more polys, but something that's just a background piece should be the lowest possible remember: _texture maps can achieve more than you might think_
- Remember general game mesh rules: should be no random holes, quads or triangles only (and start with quads only until export unless ABSOLUTELY needed), any geometry that isn't adding in anyway should be removed etc.

# Hatches
- All FT HATCHs (Floor hatches) have been beveled with 4 segments on each corner with stock settings and a value of 0.01 this should be carried over to the rest of the boat. When a hatch says say 15x25" in this case it means a plane 15 inches along the X axis and 25 inches along the Y axis and then beveled. 
- All "25" DIA WTH (Watertight Hatches) are a circle of radius 12.5" with 16 segments to save on poly count. This way if need be we can subdivide up or down in powers of 2 easily for LOD's later.

# Decks, Walls, Rooms & Pressure Hull
- All compartments with more than 1 deck level should have the deck floor separate from the pressure hull so that we can hide the pressure hull to get an "overall interior view" since in the end most of the pressure hull will be hidden anyway. The pressure hull is crucial for reference measurements however.
- The pressure hull is 26' x 26' (feet)
- When creating 'rooms' with 'walls', they are 1" (inch) thick. At any junction there should also be a section cut out for the wall that's functioning said wall. (Insert picture here). For example If I had a wall 3 feet long with another wall 90 degrees offset from it at the very end 2 feet long so an L shape I would first make a line like this _ 1 inch wide and then extrude it along the axis 3 feet. Then I would grab the end edge where the 2 foot wall goes and grab it back 1" and then extrude it forward 1" this creates a square junction. then the 2 foot wall can be extruded from the edge 90deg from the main wall (the picture will help when I have time) :: This allows for easier unwrapping and allows for loop cuts. 
- The upper decks should have an "overhead" which will make a flat roof look instead of looking up to see the rounded pressure hull. I havnt decided on a pre-set height from the top edge yet but looking at the Attack and Control center compartment .blend file should give you a good idea. I beleive they should be about 6.5' (feet) above deck height. Of course this will be different in compartments with more or less than the standard split deck layout. (top deck is right down the middle of the pressure hull 13' from top and 13' from bottom)
- Decks MUST be flat, unless it will intersect the pressure hull, then a slight angle is ok but I dont think that should be needed. Will verifiy when I flesh out the torpedo compartment and AFT compartment.
-For door information see the other wiki page "Mesh Model Formatting" generally 1/4" gap all around, origin where the 'hinges' should be, and rotated exactly 45 degrees from 'closed' while working to get a feel for the look.

# Normals
- Generally normals should face the player

# Animated parts
- Any parts that need to be animated should be their own seperate object obviously so that it can later be exported into its own file and animated. It can be a seperate mesh within a mesh in a .blend file as long as selecting the part to be animating and pressing [CTRL] + [L] (linked) does not select the rest of the mesh.


## Misc
- Any suggestions or changes please comment