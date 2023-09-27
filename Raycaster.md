Raycaster is a block that can cast rays from itself.

### **raycast(max_distance, use_fisheye, var1, var2, var3)**
* max_distance - maximum distance a ray can travel.
* use_fisheye - whenever or not use fisheye mode. If false, it will use vector rotation instead.

**If use_fisheye is true, then**
* var1 - is for pitch.
* var2 - is for yaw.
* var3 - is unused, and can be set to nil

**If use_fisheye is false, then**
* var1 - is for Y
* var2 - is for X
* var3 - is for planar distance.