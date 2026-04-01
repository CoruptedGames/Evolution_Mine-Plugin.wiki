# 🧩 Placeholders (PlaceholderAPI)

Evolution Mine has **built-in PlaceholderAPI support** with 9 ready-to-use placeholders!

---

## 🛠️ How to Use

The plugin **automatically registers** its placeholders when PlaceholderAPI is installed.

**Identifier:** `evomine`

No additional setup needed!

---

## 📂 Available Placeholders

| Placeholder | Description | Example | Output |
|---|---|---|---|
| `%evomine_havedonated_<area>%` | Items donated/used for upgrades | `%evomine_havedonated_diamondMine%` | `37` |
| `%evomine_required_<area>%` | Items needed for next upgrade | `%evomine_required_diamondMine%` | `100` |
| `%evomine_clvl_<area>%` | Current mine level | `%evomine_clvl_diamondMine%` | `2` |
| `%evomine_pos1x_<area>%` | X coordinate of position 1 | `%evomine_pos1x_diamondMine%` | `145` |
| `%evomine_pos1y_<area>%` | Y coordinate of position 1 | `%evomine_pos1y_diamondMine%` | `79` |
| `%evomine_pos1z_<area>%` | Z coordinate of position 1 | `%evomine_pos1z_diamondMine%` | `-220` |
| `%evomine_pos2x_<area>%` | X coordinate of position 2 | `%evomine_pos2x_diamondMine%` | `170` |
| `%evomine_pos2y_<area>%` | Y coordinate of position 2 | `%evomine_pos2y_diamondMine%` | `100` |
| `%evomine_pos2z_<area>%` | Z coordinate of position 2 | `%evomine_pos2z_diamondMine%` | `-190` |

---

## 💡 Usage Examples

### **Scoreboard Display**

```yaml
# In your scoreboard config:
Display:
  Line 1: "&6&lDiamond Mine"
  Line 2: "&eLevel: %evomine_clvl_diamondMine%/5"
  Line 3: "&eItems Needed: %evomine_required_diamondMine%"
  Line 4: "&eItems Donated: %evomine_havedonated_diamondMine%"
```

**In-Game Output:**
```
Diamond Mine
Level: 2/5
Items Needed: 100
Items Donated: 37
```

---

### **Chat Message**

```
/broadcast &aYou are at level &b%evomine_clvl_diamondMine%&a! Need &b%evomine_required_diamondMine%&a more items!
```

**Output:**
```
You are at level 2! Need 100 more items!
```

---

### **Admin Dashboard**

Display mine coordinates:

```
Diamond Mine Position 1: %evomine_pos1x_diamondMine%, %evomine_pos1y_diamondMine%, %evomine_pos1z_diamondMine%
Diamond Mine Position 2: %evomine_pos2x_diamondMine%, %evomine_pos2y_diamondMine%, %evomine_pos2z_diamondMine%
```

**Output:**
```
Diamond Mine Position 1: 145, 79, -220
Diamond Mine Position 2: 170, 100, -190
```

---

## 📊 Placeholder Categories

### **Progress Placeholders**

Track player progression:

```
%evomine_havedonated_<area>%    → Items used
%evomine_required_<area>%       → Items needed
%evomine_clvl_<area>%           → Current level
```

---

### **Position Placeholders**

Display mine coordinates:

```
%evomine_pos1x/y/z_<area>%      → Corner 1
%evomine_pos2x/y/z_<area>%      → Corner 2
```

---

## 🔗 Integration Examples

### **With DeluxeChat**

```
<player>: I am at mine level %evomine_clvl_myMine%
```

---

### **With AdvancedScoreboard**

```yaml
Lines:
  - "&6Mine Progress"
  - "&bLevel: %evomine_clvl_diamondMine%"
  - "&bNeeded: %evomine_required_diamondMine%"
```

---

### **With EssentialsX**

```
/setwarp mineinfo Diamond Mine - Level %evomine_clvl_diamondMine%
```

---

## ✅ Requirements

- ✅ PlaceholderAPI installed
- ✅ Evolution Mine plugin installed
- ✅ Server restarted after plugin install

---

## 🐛 Troubleshooting

**Issue:** Placeholder shows `null` or blank  
**Solution:** Make sure the mine area name is spelled correctly

**Issue:** Placeholder not updating  
**Solution:** Restart server and wait for plugin to load

**Issue:** PlaceholderAPI not working  
**Solution:** Verify PlaceholderAPI is installed: `/papi info`

---

## 💻 Code Reference

Your placeholders come from `placeholders.java`:

```java
public class placeholders extends PlaceholderExpansion {
    // Identifier: "evomine"
    // 9 placeholders available
    // Auto-updates when data changes
}
```

---

## 🎯 Tips

- **Remember:** Replace `<area>` with your actual mine name
- **Example:** `diamondMine`, `goldMine`, `stoneMine`
- **Case Sensitive:** Mine names are case-sensitive!
- **Works Everywhere:** PlaceholderAPI plugins can use these

---

## 🚀 Next Steps

- [⚡ Setup Guide](Setup-Guide) - Create mines using these placeholders
- [📋 Commands](Commands) - Learn all commands
- [⚙️ Configuration](Configuration) - Advanced customization

---

[← Back to Home](Home)