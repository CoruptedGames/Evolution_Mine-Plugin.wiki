# 📥 Installation

## 🔧 System Requirements

- **Server:** Paper 1.21 or later
- **Java:** Java 21 or higher
- **Plugins:** See dependencies below

## 📦 Dependencies (REQUIRED)

Your plugin needs these plugins installed on your server:

1. **Citizens** - For NPC support
   - [Download Citizens](https://www.spigotmc.org/resources/citizens.13811/)
   - Required for `/evo mine setNpc` command

2. **WorldEdit** - For region selection
   - [Download WorldEdit](https://enginehub.org/worldedit/)
   - Required for selection tools

3. **WorldGuard** - For region protection
   - [Download WorldGuard](https://enginehub.org/worldguard/)
   - Required for mine protection

4. **PlaceholderAPI** - For placeholder support
   - [Download PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
   - Required for built-in placeholders

---

## ✅ Installation Steps

### **Step 1: Install Dependencies**

Download and install all 4 required plugins:

```bash
# Place in /plugins/ folder
plugins/
├── Citizens.jar
├── WorldEdit.jar
├── WorldGuard.jar
└── PlaceholderAPI.jar
```


### **Step 2: Install Evolution Mine**

1. Download `EvolutionMine.jar`
2. Place in `/plugins/` folder:
   ```bash
   plugins/Evolution_Mine.jar
   ```

3. Restart server again:
   ```bash
   /restart
   ```

### **Step 3: Restart Server**

```bash
/restart
# or
/stop
(restart manually)
```

### **Step 4: Verify Installation**

1. Check server console for:
   ```
   [EvolutionMine] Evolution Mine plugin loaded successfully!
   ```

2. Run this command in-game:
   ```
   /evo help
   ```

3. If you see the help menu, **you're good!** ✅

---

## 📂 Configuration Files

After first startup, these files are created:

```
plugins/Evolution_Mine/
├── config.yml                (Main settings)
├── areas.yml                 (Mine data)
└── lang/languages.yml        (Custom messages)
```

---

## 🚀 Next Steps

- [⚡ Setup Guide](Setup‐Guide) - Learn how to create your first mine
- [📋 Commands](Commands) - See all available commands
- [⚙️ Configuration](Configuration) - Customize settings

---

## ❌ Troubleshooting Installation

**Issue:** Plugin doesn't load  
**Solution:** Make sure ALL 4 dependencies are installed

**Issue:** `/evo help` doesn't work  
**Solution:** Check that you have `evomine.admin` permission

**Issue:** NPC commands fail  
**Solution:** Make sure Citizens plugin is properly installed

> 📞 Need help? Check [Troubleshooting](Troubleshooting) page for more solutions!