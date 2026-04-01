# ⚡ Setup Guide

Complete step-by-step tutorial for creating your first mine!

---

## 🎯 Creating a Diamond Mine

This guide will walk through creating a **Diamond Mine** from scratch.

### **Step 1: Create the mine**

```
/evo mine setArea diamondMine
```

✅ **Output:** "New Area Created with name diamondMine"

---

### **Step 2: Set first corner position**

1. Look at the first corner block of your mine area
2. Run:
```
/evo mine setPos1 diamondMine
```

✅ **Output:** "Position 1 for area diamondMine set at 100, 60, -200"

---

### **Step 3: Set second corner position**

1. Look at the opposite corner block (diagonal)
2. Run:
```
/evo mine setPos2 diamondMine
```

✅ **Output:** "Position 2 for area diamondMine set at 150, 80, -150"

The two positions form a **cuboid region** (3D box) for your mine.

---

### **Step 4: Set maximum level**

Decide how many upgrade levels you want (5-10 recommended):

```
/evo mine setMaxLvl diamondMine 5
```

✅ **Output:** "Max level for area diamondMine set to 5"

---

### **Step 5: Set upgrade currency**

1. Hold the upgrade item in your main hand
   - Recommend: EMERALD, DIAMOND, GOLD_INGOT, or custom token
2. Run:
```
/evo mine setItem diamondMine
```

✅ **Output:** "Item for area diamondMine set to EMERALD"

Now players need EMERALDS to upgrade this mine!

---

### **Step 6: Set requirements per level**

Define how many emeralds needed for each level:

```
/evo mine setReq diamondMine 1 10
/evo mine setReq diamondMine 2 25
/evo mine setReq diamondMine 3 50
/evo mine setReq diamondMine 4 100
/evo mine setReq diamondMine 5 200
```

✅ **Output:** "Requirements for area diamondMine set..."

Now:
- Level 1 = 10 emeralds
- Level 2 = 25 emeralds
- Level 3 = 50 emeralds
- Level 4 = 100 emeralds
- Level 5 = 200 emeralds

---

### **Step 7: Add blocks for each level**

#### **Level 1 - Beginner (100% Stone)**

1. Hold STONE in hand
2. Run:
```
/evo mine addBlock diamondMine 1 100
```

✅ Level 1 spawns only stone ore

---

#### **Level 2 - Early (70% Coal, 30% Stone)**

1. Hold COAL_ORE in hand
2. Run:
```
/evo mine addBlock diamondMine 2 70
```

3. Hold STONE in hand
4. Run:
```
/evo mine addBlock diamondMine 2 30
```

✅ Level 2 spawns coal and stone

---

#### **Level 3 - Mid (60% Iron, 30% Coal, 10% Gold)**

1. Hold IRON_ORE: `/evo mine addBlock diamondMine 3 60`
2. Hold COAL_ORE: `/evo mine addBlock diamondMine 3 30`
3. Hold GOLD_ORE: `/evo mine addBlock diamondMine 3 10`

✅ Level 3 spawns iron, coal, and gold

---

#### **Level 4 - Advanced (50% Diamond, 30% Gold, 20% Iron)**

1. Hold DIAMOND_ORE: `/evo mine addBlock diamondMine 4 50`
2. Hold GOLD_ORE: `/evo mine addBlock diamondMine 4 30`
3. Hold IRON_ORE: `/evo mine addBlock diamondMine 4 20`

✅ Level 4 spawns diamonds as main ore!

---

#### **Level 5 - Elite (80% Diamond, 15% Emerald, 5% Gold)**

1. Hold DIAMOND_ORE: `/evo mine addBlock diamondMine 5 80`
2. Hold EMERALD_ORE: `/evo mine addBlock diamondMine 5 15`
3. Hold GOLD_ORE: `/evo mine addBlock diamondMine 5 5`

✅ Level 5 is the best mine!

---

### **Step 8: Set regeneration delay**

How often should the mine refill with new ore?

```
/evo mine setDelay diamondMine 300
```

✅ Mine refills every **5 minutes** (300 seconds)

**Time Reference:**
- 60 = 1 minute
- 300 = 5 minutes
- 600 = 10 minutes
- 1800 = 30 minutes

---

### **Step 9: Set safe teleport height**

Prevents players from suffocating when mine regenerates:

1. Stand on top of the mine at a safe location
2. Run:
```
/evo mine setloctp diamondMine
```

✅ **Output:** "Teleport location for area diamondMine set at X, Y, Z"

---

### **Step 10: Set mine type**

Choose between static (normal) or dynamic (expanding):

**For Static Mine (Recommended for beginners):**
```
/evo mine settype diamondMine static
```

✅ **Output:** "Mine Type set to static"

**For Dynamic Mine:**
```
/evo mine settype diamondMine dynamic up 3
```
- Expands upward 3 layers each regeneration

---

### **Step 11: Link an NPC (Optional)**

Allow players to upgrade via NPC:

```
/evo mine setNpc diamondMine
```

📝 **Message:** "Please right-click on the NPC you want to associate with area diamondMine."

1. Find a Citizens NPC
2. Right-click it to confirm
3. ✅ NPC is now linked!

---

### **Step 12: Verify setup**

List all your mines to confirm:

```
/evo mine listArea
```

✅ **Output:**
```
--- List of Areas ---
- diamondMine
```

**Done!** 🎉 Your diamond mine is ready!

---

## 🎮 How Players Use It

1. Player enters diamondMine at Level 1
2. Mines STONE ore, collects emeralds
3. Gets 10 emeralds, upgrades to Level 2
4. Mine regenerates with COAL ORE
5. Repeats until reaching Level 5 (diamond ore)
6. Enjoys the best ores! 💎

---

## 📋 Complete Command List (Copy & Paste)

```bash
# Step 1-3: Create and set positions
/evo mine setArea diamondMine
/evo mine setPos1 diamondMine
/evo mine setPos2 diamondMine

# Step 4-5: Levels and currency
/evo mine setMaxLvl diamondMine 5
/evo mine setItem diamondMine

# Step 6: Requirements
/evo mine setReq diamondMine 1 10
/evo mine setReq diamondMine 2 25
/evo mine setReq diamondMine 3 50
/evo mine setReq diamondMine 4 100
/evo mine setReq diamondMine 5 200

# Step 7: Blocks (Level 1)
# Hold STONE, then:
/evo mine addBlock diamondMine 1 100

# Blocks (Level 2)
# Hold COAL_ORE, then:
/evo mine addBlock diamondMine 2 70
# Hold STONE, then:
/evo mine addBlock diamondMine 2 30

# Blocks (Level 3)
# Hold IRON_ORE, then:
/evo mine addBlock diamondMine 3 60
# Hold COAL_ORE, then:
/evo mine addBlock diamondMine 3 30
# Hold GOLD_ORE, then:
/evo mine addBlock diamondMine 3 10

# Blocks (Level 4)
# Hold DIAMOND_ORE, then:
/evo mine addBlock diamondMine 4 50
# Hold GOLD_ORE, then:
/evo mine addBlock diamondMine 4 30
# Hold IRON_ORE, then:
/evo mine addBlock diamondMine 4 20

# Blocks (Level 5)
# Hold DIAMOND_ORE, then:
/evo mine addBlock diamondMine 5 80
# Hold EMERALD_ORE, then:
/evo mine addBlock diamondMine 5 15
# Hold GOLD_ORE, then:
/evo mine addBlock diamondMine 5 5

# Step 8-12: Final settings
/evo mine setDelay diamondMine 300
/evo mine setloctp diamondMine
/evo mine settype diamondMine static
/evo mine setNpc diamondMine
/evo mine listArea
```

---

## 💡 Tips & Best Practices

- ✅ Set maxLevel **before** adding blocks
- ✅ Keep percentages realistic (50-100% total per level)
- ✅ Set delays between 300-1800 seconds (5-30 mins)
- ✅ Stand on TOP of mine when setting teleport location
- ✅ Test the mine before adding to server
- ✅ Use logical progression (easy → hard)

---

## 🚀 Next Steps

- [🧩 Placeholders](Placeholders) - Display mine info
- [🔑 Permissions](Permissions) - Manage access
- [⚙️ Configuration](Configuration) - Advanced settings
- [❓ FAQ](FAQ) - Common questions

---

[← Back to Home](Home)