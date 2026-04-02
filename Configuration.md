# ⚙️ Configuration

Learn how to customize Evolution Mine for your server.

---

## 📂 Configuration Files Location

After plugin installation, config files are created at:

```
plugins/Evolution_Mine/
├── config.yml             (Main settings)
├── areas.yml              (Mine data)
└── lang/(languagefiles)   (Custom messages)
```

---

## 📋 config.yml

### **Main Settings**

```yaml
delay-time-intraction: 5 # Time (in seconds) a player must wait before interacting with an NPC again
target-block-distance: 100 # Maximum distance (in blocks) at which a target block can be detected
mine-updater-debug: false # Enable (true) to log mine updater debug information in the console
update-notify: true # Enable (true) to receive notifications when a new update is available
language: en # Language file to use (enter filename without .yml)

# Available Language Codes:
#   en      → English 
#   zh_CN   → Chinese (Simplified) 
#   es_ES   → Spanish 
#   fr_FR   → French 
#   de_DE   → German 
#   ja_JP   → Japanese 
#   pt_BR   → Portuguese (Brazil) 
#   ru_RU   → Russian 
#   ko_KR   → Korean 
#   it_IT   → Italian 
#   pl_PL   → Polish 
#   tr_TR   → Turkish 
#   hi       → Hindi 
#   hi_en   → Hinglish 

settings:
  autoname-item: true # If true, the item will use its default name; if false, a custom message from the language file will be used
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

## 📋 Messages

Customize all messages sent to players in lang/(language).yml.

---



## 📝 Editing Configuration Files



### **Step 1: Edit the file**

Use any text editor (Notepad++, VS Code, etc.)

### **Step 2: Save the file**

Make sure formatting is correct (YAML is whitespace-sensitive!)

### **Step 3: Reload plugin**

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
ETC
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