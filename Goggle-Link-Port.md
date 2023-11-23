### Goggle Link Port is a block that allows computer to interact with linked goggles.
Peripheral name - "goggle_link_port"

To link goggles you need to rclick with them on the port.

Port can have any amount of goggles linked to it but goggles can only be linked to one port.

Goggles only work when they are being worn by an entity (player or some other entity like a zombie or smth.) and said entity is in the same dimension of the port.

Goggles update and process requests on every inventory tick.

Right now there are two types of goggles:
* Status Goggles - can give various status parameters of the wearer (pos, eye height, look angle, health, etc.)
* Range Goggles - can raycast from the head of the wearer.

#### getConnected()
Returns a table of {uuid: {functions and type}}, with functions depending on the type of the goggles. The type is always present

#### terminateAll()
If glasses had some request already (like a batch raycast) it will terminate it, otherwise do nothing.

### Status Goggles
If the goggles are of the "Status Goggles" type, then the returning table will have:
#### getInfo(immediately_execute)
A function that will return various data about the wearer. Can return an error if connection was terminated. Look [here](https://github.com/SuperSpaceEye/Some-Peripherals/blob/1.18.2/common/src/main/kotlin/net/spaceeye/someperipherals/LinkPortUtils/entityToMap.kt) for all the data that will be returned.
It automatically yields until it gets the data or gets an error.

* immediately_execute (D True) - if true, will immediately execute function. If false will return a table of: {"begin": function, "terminate": function}. 

### Range Goggles
Has all the functions of the "Status Goggles", but with additional:
#### raycast(distance, {var1, var2, var3}, euler_mode, do_cache)
Will raycast from the wearers head with central direction being their look angle.

Parameters work the same as in raycaster.

#### queueRaycasts(distance, batch, euler_mode, do_cache, check_for_blocks_in_world)
Because "Range Goggles" only update on every inventory tick, for mass raycasting you need to use this function. It will return results in the order of the batch.

* batch - a list of tables {var1, var2, var3}. All values should be defined, even if in euler_mode var3 is unused.

Other parameters work the same as in raycaster.

#### getQueuedData()
Will return a table of

* "is_done" - if the batch raycasting is done. After the table is returned with "is_done" true, the next call of getQueuedData will not return anything.
* "results" - results in the order of the batch. Results will be partial if it's not done.

#### getConfigInfo()
returns a table of {string=value} from raycaster server config + other stuff.