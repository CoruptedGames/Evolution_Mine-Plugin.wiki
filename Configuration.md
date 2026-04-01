# ⚙️ Configuration

Learn how to customize Evolution Mine for your server.

---

## 📂 Configuration Files Location

After plugin installation, config files are created at:

```
plugins/Evolution_Mine/
├── config.yml          (Main settings)
├── areas.yml           (Mine data)
└── messages.yml        (Custom messages)
```

---

## 📋 config.yml

### **Main Settings**

```yaml
# Main plugin configuration
plugin-name: "Evolution Mine"
version: "1.0"

# Block selection distance (in blocks)
target-block-distance: 100

# Mine update interval (in ticks)
# Default: 20 ticks = 1 second
update-interval: 20

# Enable debug mode
debug: false
```

---

## 📋 areas.yml

This file stores all your mine data.

### **Example Mine Entry**

```yaml
areas:
  diamondMine:
    world: "world"
    currentLevel: 2
    havedonated: 37
    maxLevel: 5
    item: "EMERALD"
    delay: 300
    tplocy: 80
    type: "static"
    
    pos1:
      x: 100
      y: 60
      z: -200
    
    pos2:
      x: 150
      y: 80
      z: -150
    
    levels:
      1:
        required: 10
        blocks:
          STONE:
            persentage: 100
      
      2:
        required: 25
        blocks:
          COAL_ORE:
            persentage: 70
          STONE:
            persentage: 30
    
    linkedAreas: []
```

### **Field Explanations**

| Field | Purpose | Example |
|---|---|---|
| `world` | World the mine is in | `world`, `nether`, `end` |
| `currentLevel` | Current upgrade level | `2` |
| `havedonated` | Items used for upgrades | `37` |
| `maxLevel` | Maximum possible level | `5` |
| `item` | Upgrade currency item | `EMERALD` |
| `delay` | Regeneration delay (seconds) | `300` |
| `tplocy` | Teleport Y-height | `80` |
| `type` | Mine type | `static` or `dynamic` |
| `pos1/pos2` | Corner coordinates | X, Y, Z values |
| `levels.N.required` | Items needed for level N | `10`, `25`, `100` |
| `levels.N.blocks` | Blocks at level N | Block type + percentage |
| `linkedAreas` | Child areas | Array of area names |

---

## 📋 messages.yml

Customize all messages sent to players.

### **Available Messages**

```yaml
messages:
  # General messages
  enter-number-number-of-item: "Enter the number of items:"
  cancel: "Operation cancelled."
  
  # Mine creation messages
  area-created: "Area created successfully!"
  area-deleted: "Area deleted!"
  area-not-found: "Area not found!"
  
  # Position messages
  pos-set: "Position set!"
  no-block-in-sight: "No block in sight!"
  
  # Upgrade messages
  upgrade-successful: "Mine upgraded!"
  not-enough-items: "Not enough items!"
  max-level-reached: "Maximum level reached!"
  
  # Error messages
  permission-denied: "You don't have permission!"
  not-in-game: "This command can only be run in-game!"
```

---

## 🔧 Configuration Best Practices

### **Recommended Settings**

**For Small Servers (10-50 players):**
```yaml
target-block-distance: 100
update-interval: 20
debug: false
```

**For Medium Servers (50-200 players):**
```yaml
target-block-distance: 150
update-interval: 30
debug: false
```

**For Large Servers (200+ players):**
```yaml
target-block-distance: 200
update-interval: 50
debug: false
```

---

## 📝 Editing Configuration Files

### **Step 1: Stop the server**

```bash
/stop
```

### **Step 2: Edit the file**

Use any text editor (Notepad++, VS Code, etc.)

### **Step 3: Save the file**

Make sure formatting is correct (YAML is whitespace-sensitive!)

### **Step 4: Restart server**

```bash
/start
```

### **Step 5: Reload plugin**

```bash
/evo reload
```

---

## ✅ Verify Configuration

After editing, check for errors:

```bash
/evo reload
```

If there are no errors in console, config is valid!

---

## 🚨 Common Configuration Mistakes

### **Mistake 1: Wrong YAML Spacing**

❌ **Wrong:**
```yaml
areas:
diamondMine:     # Missing spacing!
```

✅ **Correct:**
```yaml
areas:
  diamondMine:   # 2 spaces indent
```

---

### **Mistake 2: Wrong Item Names**

❌ **Wrong:**
```yaml
item: "emerald"  # Lowercase
```

✅ **Correct:**
```yaml
item: "EMERALD"  # Uppercase
```

---

### **Mistake 3: Percentage Over 100**

❌ **Wrong:**
```yaml
DIAMOND_ORE:
  persentage: 150  # Too high!
```

✅ **Correct:**
```yaml
DIAMOND_ORE:
  persentage: 80   # Valid (1-100)
```

---

## 🛠️ Advanced Configuration

### **Custom Block Names**

Use any Minecraft material:

```yaml
DIAMOND_ORE
EMERALD_ORE
GOLD_ORE
IRON_ORE
COAL_ORE
LAPIS_ORE
REDSTONE_ORE
COPPER_ORE
AMETHYST_BLOCK
```

---

### **Custom Mine Types**

**Static Mine:**
```yaml
type: "static"
```

**Dynamic Mine (Upward):**
```yaml
type:
  dynamic:
    update: "up"
    layer: 5
```

**Dynamic Mine (Downward):**
```yaml
type:
  dynamic:
    update: "down"
    layer: 3
```

---

## 💾 Backup Configuration

Always backup your config files!

```bash
# Copy backup
cp plugins/Evolution_Mine/areas.yml plugins/Evolution_Mine/areas.yml.backup
```

---

## 🔄 Reload Configuration

After editing, reload without restart:

```bash
/evo reload
```

This updates:
- config.yml
- messages.yml
- areas.yml
- Mine updater system

---

## 🚀 Next Steps

- [⚡ Setup Guide](Setup-Guide) - Create mines
- [📋 Commands](Commands) - Learn commands
- [❓ FAQ](FAQ) - Common questions

---

[← Back to Home](Home)