# Commands 

Complete list of all Evolution Mine commands.

**Permission Required:** `evomine.admin`
**Note : `/evo yes/no`** No Permission Required

---

## 🆘 Help & Info Commands

### **/evo**
- **Description:** Show basic welcome message
- **Usage:** `/evo`
- **Output:** Welcome message with command tips

### **/evo help**
- **Description:** Display all commands with hover descriptions
- **Usage:** `/evo help`
- **Features:** Colored text, hover tooltips, click-to-suggest

### **/evo guide**
- **Description:** Show step-by-step setup guide
- **Usage:** `/evo guide`
- **Includes:** 7-step process, recommended order, descriptions

### **/evo reload**
- **Description:** Reload all plugin configurations
- **Usage:** `/evo reload`
- **Updates:** Config, messages, areas, updater system

---

## ⛏️ Mine Creation Commands

### **/evo mine setArea <areaName>**
- **Description:** Create a new mine region
- **Parameters:** `<areaName>` - Mine name (no spaces)
- **Example:** `/evo mine setArea diamondMine`
- **Output:** "New Area Created with name diamondMine"

### **/evo mine setPos1 <areaName>**
- **Description:** Set the FIRST corner position
- **Parameters:** `<areaName>` - Mine name
- **How to use:** Look at a block, run command
- **Max Distance:** 100 blocks (Note - Change this distance in config.yml)
- **Example:** `/evo mine setPos1 diamondMine`
- **Output:** "Position 1 for area diamondMine set at X, Y, Z"

### **/evo mine setPos2 <areaName>**
- **Description:** Set the SECOND corner position
- **Parameters:** `<areaName>` - Mine name
- **How to use:** Look at opposite corner block, run command
- **Max Distance:** 100 blocks (Note - Change this distance in config.yml)
- **Example:** `/evo mine setPos2 diamondMine`
- **Output:** "Position 2 for area diamondMine set at X, Y, Z"
- **Note:** pos1 and pos2 form a cuboid region

---

## ⚙️ Configuration Commands

### **/evo mine setMaxLvl <areaName> <maxLevel>**
- **Description:** Set maximum upgrade level
- **Parameters:** 
  - `<areaName>` - Mine name
  - `<maxLevel>` - Maximum level (integer)
- **Example:** `/evo mine setMaxLvl diamondMine 10`
- **Output:** "Max level for area diamondMine set to 10"
- **Must be set BEFORE adding blocks/requirements**

### **/evo mine setItem <areaName>**
- **Description:** Set upgrade CURRENCY item
- **Parameters:** `<areaName>` - Mine name
- **How to use:** Hold item in hand, run command
- **Example:** Hold EMERALD, `/evo mine setItem diamondMine`
- **Output:** "Item for area diamondMine set to EMERALD"
- **Supports:** Any Minecraft item

### **/evo mine setDelay <areaName> <seconds>**
- **Description:** Set mine regeneration delay
- **Parameters:** 
  - `<areaName>` - Mine name
  - `<seconds>` - Delay in seconds
- **Example:** `/evo mine setDelay diamondMine 300`
- **Output:** "Delay for area diamondMine set to 300 seconds"
- **Time Reference:** 60=1min, 300=5min, 600=10min, 1800=30min

### **/evo mine setloctp <areaName>**
- **Description:** Set safe teleport height (anti-suffocation)
- **Parameters:** `<areaName>` - Mine name
- **How to use:** Stand at safe location, run command
- **Example:** `/evo mine setloctp diamondMine`
- **Output:** "Teleport location for area diamondMine set at X, Y, Z"
- **Pro Tip:** Stand on top of mine at comfortable height

### **/evo mine settype <areaName> <static|dynamic> [up|down] [layers]**
- **Description:** Set mine type
- **Parameters:**
  - `<areaName>` - Mine name
  - `<static|dynamic>` - Mine type
  - `[up|down]` - Direction (dynamic only)
  - `[layers]` - Layer count (dynamic only)

**For Static Mines:**
```
/evo mine settype diamondMine static
```
Output: "Mine Type set to static"

**For Dynamic Mines:**
```
/evo mine settype diamondMine dynamic up 5
```
Output: "Mine Type set to Dynamic and will update upward and will change 5 layers"

---

## 🧱 Block & Requirement Commands

### **/evo mine addBlock <areaName> <level> <percentage>**
- **Description:** Add block to level with percentage
- **Parameters:**
  - `<areaName>` - Mine name
  - `<level>` - Level number
  - `<percentage>` - Spawn percentage (1-100)
- **How to use:** Hold block in hand, run command
- **Example:** 
  ```
  Hold STONE in hand
  /evo mine addBlock diamondMine 1 100
  ```
- **Output:** "Block STONE with percentage 100% added to area diamondMine For level 1"
- **Rules:** Must set maxLevel first, percentage 1-100

### **/evo mine setReq <areaName> <level> <requiredAmount>**
- **Description:** Set items required for upgrade
- **Parameters:**
  - `<areaName>` - Mine name
  - `<level>` - Level number
  - `<requiredAmount>` - Items needed (integer)
- **Example:** 
  ```
  /evo mine setReq diamondMine 1 10
  /evo mine setReq diamondMine 5 200
  ```
- **Output:** "Requirements for area diamondMine set to level 1 and item number 10"

---

## 🎭 NPC Commands

### **/evo mine setNpc <areaName>**
- **Description:** Link Citizens NPC to mine
- **Parameters:** `<areaName>` - Mine name
- **How to use:**
  1. Run command
  2. See message: "Please right-click on the NPC..."
  3. Right-click on a Citizens NPC
- **Example:** `/evo mine setNpc diamondMine`
- **Requires:** Citizens plugin

---

## 🔗 Area Linking Commands

### **/evo mine linkArea <parentArea> <childArea>**
- **Description:** Link child mine to parent
- **Parameters:**
  - `<parentArea>` - Parent mine name
  - `<childArea>` - Child mine name
- **Example:** `/evo mine linkArea mainMine diamondMine`
- **Output:** "Area mainMine has been linked to diamondMine"

### **/evo mine unlinkArea <parentArea> <childArea>**
- **Description:** Unlink child from parent
- **Parameters:**
  - `<parentArea>` - Parent mine name
  - `<childArea>` - Child mine name
- **Example:** `/evo mine unlinkArea mainMine diamondMine`
- **Output:** "Area mainMine has been unlinked from diamondMine"

---

## 📊 Management Commands

### **/evo mine listArea**
- **Description:** List all created mines
- **Usage:** `/evo mine listArea`
- **Example Output:**
  ```
  --- List of Areas ---
  - diamondMine
  - goldMine
  - emeraldMine
  ```

### **/evo mine removeArea <areaName>**
- **Description:** Delete a mine (PERMANENT!)
- **Parameters:** `<areaName>` - Mine name
- **Example:** `/evo mine removeArea oldMine`
- **Output:** "Area oldMine has been removed."
- **⚠️ WARNING:** Data cannot be recovered!

---

## 📊 Command Summary Table

| Command | Function | Required |
|---|---|---|
| `/evo` | Info | ✅ admin |
| `/evo help` | Help menu | ✅ admin |
| `/evo guide` | Setup guide | ✅ admin |
| `/evo reload` | Reload config | ✅ admin |
| `/evo mine setArea` | Create mine | ✅ admin |
| `/evo mine setPos1` | Set corner 1 | ✅ admin |
| `/evo mine setPos2` | Set corner 2 | ✅ admin |
| `/evo mine setMaxLvl` | Set max level | ✅ admin |
| `/evo mine setItem` | Set currency | ✅ admin |
| `/evo mine setDelay` | Set regen delay | ✅ admin |
| `/evo mine setloctp` | Set teleport | ✅ admin |
| `/evo mine settype` | Set mine type | ✅ admin |
| `/evo mine addBlock` | Add block | ✅ admin |
| `/evo mine setReq` | Set requirement | ✅ admin |
| `/evo mine setNpc` | Link NPC | ✅ admin |
| `/evo mine linkArea` | Link areas | ✅ admin |
| `/evo mine unlinkArea` | Unlink areas | ✅ admin |
| `/evo mine listArea` | List mines | ✅ admin |
| `/evo mine removeArea` | Delete mine | ✅ admin |
| `/evo yes` | To donation | No Permission |
| `/evo no` | Cancel donation | No Permission |

**Total: 21 Commands**

---

## 💡 Tips

- All commands require `evomine.admin` permission
- Use `/evo help` to see hover descriptions in-game
- Use `/evo guide` for step-by-step tutorial
- After editing configs, run `/evo reload`

---

[← Back to Home](Home)