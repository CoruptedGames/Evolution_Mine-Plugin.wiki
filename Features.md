# ✨ Features

## 🎯 Core Features

### **1. Mine Area Creation & Management**

- Create unlimited named mine regions
- Define exact boundaries with corner positions
- Store mine data persistently
- List, view, and delete mines anytime

**Commands:**
```
/evo mine setArea <name>
/evo mine setPos1 <name>
/evo mine setPos2 <name>
/evo mine listArea
/evo mine removeArea <name>
```

---

### **2. Progressive Upgrade Levels**

- Set maximum upgrade levels per mine
- Players upgrade mines by spending currency
- Each level requires specific number of items
- Higher levels = better ore distribution

**Example:**
```yaml
Level 1: 100% Stone
Level 2: 70% Coal + 30% Stone
Level 3: 50% Iron + 40% Coal + 10% Gold
Level 5: 80% Diamond + 20% Emerald
```

**Commands:**
```
/evo mine setMaxLvl <area> <level>
/evo mine setReq <area> <level> <amount>
```

---

### **3. Block Distribution System**

- Assign different blocks/ores to each level
- Set spawn percentages for each block
- Multiple blocks per level with different chances
- Complete customization

**Commands:**
```
/evo mine addBlock <area> <level> <percentage>
```

---

### **4. Automatic Mine Regeneration**

- Mines refill on configurable timer
- Blocks spawn based on current mine level
- Prevents block suffocation
- Infinite ore supply

**Commands:**
```
/evo mine setDelay <area> <seconds>
/evo mine setloctp <area>
```

---

### **5. Static vs Dynamic Mine Types**

**Static Mines:**
- Traditional mines that don't change shape
- Only block types change with levels

**Dynamic Mines:**
- Mines that expand upward or contract downward
- Configurable number of layers that change
- More complex progression

**Commands:**
```
/evo mine settype <area> <static|dynamic> [up|down] [layers]
```

---

### **6. Hierarchical Area Linking**

- Link child mines to parent mines
- Create complex mine structures
- Organize mines into groups
- Unlink whenever needed

**Commands:**
```
/evo mine linkArea <parent> <child>
/evo mine unlinkArea <parent> <child>
```

---

### **7. NPC Integration** 🎭

- Link Citizens NPCs to each mine
- Players right-click NPC to upgrade
- Create shop-like experience
- Professional feel for servers

**Commands:**
```
/evo mine setNpc <area>
(Right-click NPC to confirm)
```

---

### **8. Safe Teleportation** 🛡️

- Set safe Y-coordinate for each mine
- Prevents players from suffocating in blocks
- Automatic teleport on mine regeneration
- Players stay safe

**Commands:**
```
/evo mine setloctp <area>
```

---

### **9. Permission System** 🔐

- `evomine.admin` permission for all admin commands
- Prevent non-admins from modifying mines
- Easy permission management with LuckPerms

---

### **10. Built-in PlaceholderAPI Support** 🧩

- 9 ready-to-use placeholders
- Display mine info on scoreboards
- Integrate with GUIs and chat
- No extra plugins needed!

**Placeholders:**
```
%evomine_havedonated_<area>%
%evomine_required_<area>%
%evomine_clvl_<area>%
%evomine_pos1x/y/z_<area>%
%evomine_pos2x/y/z_<area>%
```

---

## 📊 Feature Comparison

| Feature | Available | Command |
|---|---|---|
| Multiple mine areas | ✅ | `/evo mine setArea` |
| Mine levels/progression | ✅ | `/evo mine setMaxLvl` |
| Block distribution | ✅ | `/evo mine addBlock` |
| Auto-regeneration | ✅ | `/evo mine setDelay` |
| NPC shops | ✅ | `/evo mine setNpc` |
| Dynamic mines | ✅ | `/evo mine settype` |
| Area linking | ✅ | `/evo mine linkArea` |
| PlaceholderAPI | ✅ | Built-in |
| Safe teleport | ✅ | `/evo mine setloctp` |
| Permission control | ✅ | `evomine.admin` |

---

## 🚀 Next Steps

- [⚡ Setup Guide](Setup-Guide) - Create your first mine
- [📋 Commands](Commands) - Learn all commands
- [🧩 Placeholders](Placeholders) - Use placeholders in your server

---

**All features work with Paper 1.21 and tested on 1.21.1.1!** ✅