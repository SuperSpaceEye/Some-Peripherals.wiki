### Radar is a block that can scan for entities and VS ships in a radius.
Peripheral name - "sp_radar"

If radar is on the VS ship, then it will scan from "world" position instead.

If radar is on the VS ship, the first ship item will be of the ship the radar is on.

All radar functions are yielding.

#### **scan(radius)**
* radius - radius of the scan

It will return a list of entity data, and then ship data. If it's an entity, item will have "is_entity"=true entry, if it's a ship it will have "is_ship"=true entry.

#### **scanForPlayers(radius)**
Will only scan for players in radius. More efficient than scanning for entities.

#### **scanForEntities(radius)**
If scan takes more than a 1000ms (configurable), it will terminate scan.

#### **scanForShips(radius)***
Scans for VS ships if VS is installed

#### **getConfigInfo()**