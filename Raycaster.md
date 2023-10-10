### Raycaster is a block that can cast rays from itself.
Peripheral name - "raycaster"

Raycaster can detect both blocks and entities. For blocks it detects its hitbox, and for entities it detects its bounding box. If Valkyrien Skies is installed, it can also detect blocks on VS ships, and cast rays from VS ships. Raycaster has peripheral name "raycaster"

#### **raycast(max_distance, euler_mode, var1, var2, var3)**
* max_distance - maximum distance a ray can travel.
* euler_mode (D false) - whenever or not to use euler mode. If false, it will use vector rotation instead.

**If euler_mode is true, then**
* var1 (D 0) - is for pitch.
* var2 (D 0) - is for yaw.
* var3 - is unused, and can be set to nil

Pitch and yaw are bounded between -pi/2 and pi/2 (configurable in config) and are in radians.

**If euler_mode is false, then**
* var1 (D 0) - is for Y.
* var2 (D 0) - is for X.
* var3 (D 1) - is for planar distance. Controls FOV of a raycaster.

X and Y are unbounded and can be set to any value, but planar distance should be at least 0.01 (i recommend 1). <1 - closer, >1 - farther out.

#### **addStickers(state)**
* state - if true, will change texture of the raycaster to the one with stickers on it's sides. If false, to the one without stickers.

#### **getConfigInfo()**
Returns a table of Pair<String, value> from raycaster server config.

### **Raycaster Responses**
Raycaster can return several responses depending on what it hit, all of which are tables containing some data.

**If block was hit**
* "is_block" - the boolean "true"
* "hit_pos" - position in world where ray intersects with block hitbox.
* "abs_pos" - absolute position of a block that it hit
* "distance" - euclidean distance to a collision point with the block
* "block_type" - a string containing type of a block it hit

**If entity was hit**
* "is_entity" - the boolean "true"
* "hit_pos" - position in world where ray intersects with entity hitbox.
* "abs_pos" - absolute position of hit entity
* "distance" - euclidean distance to the collision point with the entity
* "descriptionId" - a string containing type of hit entity

**If block on VS ship was hit** - The same as when normal block is hit, but with
* "ship_id" - id of a ship
* "hit_pos" - position in world where ray intersects with projection of shipyard block 
* "hit_box_ship" - position in world where ray actually intersects with block.

**If nothing was hit**
* "is_block" - the boolean "true"
* "distance" - max_distance given to function, or max_distance set by config, whichever is less.
* "block_type" - a string containing "block.minecraft.air"

**If an error happened** - This should never happen, but if it did, then:
* "error" - a string with an error.