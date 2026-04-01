# ❌ Troubleshooting

Common issues and solutions for Evolution Mine.

---

## ⚠️ Installation Issues

### **Issue: Plugin doesn't load**

**Error Message:**
```
[ERROR] Could not load plugin from file Evolution_Mine.jar
```

**Solutions:**
1. ✅ Check Java version: Must be Java 17+
2. ✅ Verify dependencies are installed:
   - Citizens
   - WorldEdit
   - WorldGuard
   - PlaceholderAPI
3. ✅ Check plugin JAR isn't corrupted
4. ✅ Check paper version: Must be 1.21+

---

### **Issue: Missing dependency error**

**Error Message:**
```
[ERROR] Citizens not found! Evolution Mine disabled.
```

**Solution:** Install missing plugin:
- [Citizens](https://www.spigotmc.org/resources/citizens.13811/)
- [WorldEdit](https://enginehub.org/worldedit/)
- [WorldGuard](https://enginehub.org/worldguard/)
- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)

---

## 🎮 Command Issues

### **Issue: `/evo help` doesn't work**

**Error Message:**
```
This command can only be run ingame by operators
```

**Solutions:**
1. ✅ Make sure you're in-game (not console)
2. ✅ Make sure you have `evomine.admin` permission:
   ```bash
   /lp user <you> permission set evomine.admin true
   ```
3. ✅ Restart server if permission just added

---

### **Issue: `/evo mine setPos1` shows "No block in sight"**

**Error Message:**
```
No block in sight! Make sure you're looking at a block within 100 blocks.
```

**Solutions:**
1. ✅ Look directly at a block
2. ✅ Stand closer to the block (within 100 blocks)
3. ✅ Don't look at the sky or void
4. ✅ Increase `target-block-distance` in config.yml:
   ```yaml
   target-block-distance: 150
   ```

---

### **Issue: Commands say "Area does not exist"**

**Error Message:**
```
Area diamondMine does not exist.
```

**Solutions:**
1. ✅ Check mine name spelling (case-sensitive!)
2. ✅ List existing mines: `/evo mine listArea`
3. ✅ Create the mine first: `/evo mine setArea diamondMine`

---

## ⛏️ Mining Issues

### **Issue: Mine doesn't regenerate**

**Problem:** Blocks don't respawn

**Solutions:**
1. ✅ Check delay is set: `/evo mine setDelay <area> 300`
2. ✅ Check delay is reasonable (not too high):
   - 60 = 1 minute
   - 300 = 5 minutes (recommended)
   - 1800 = 30 minutes
3. ✅ Check plugin is running: `/evo help`
4. ✅ Check permissions on mine region (WorldGuard)

---

### **Issue: Players suffocate in blocks during regen**

**Problem:** Players die when mine regenerates

**Solution:** Set safe teleport location:
```bash
/evo mine setloctp <area>
```

1. Stand on TOP of the mine (safe area)
2. Run command
3. Players will teleport to this height when mine regens

---

### **Issue: Wrong blocks spawning**

**Problem:** Blocks don't match what you configured

**Solutions:**
1. ✅ Check block names are UPPERCASE: `DIAMOND_ORE` not `diamond_ore`
2. ✅ Check percentages add up correctly
3. ✅ Check current level: `%evomine_clvl_<area>%`
4. ✅ Verify blocks in config: `/evo reload`

---

## 🔧 Configuration Issues

### **Issue: "First Set Max level"**

**Error Message:**
```
First Set Max level
```

**Cause:** Trying to add blocks before setting max level

**Solution:** Set max level first:
```bash
/evo mine setMaxLvl <area> 5
```

Then add blocks.

---

### **Issue: "You're trying to set for bigger level"**

**Error Message:**
```
You are trying to set for bigger level than you set
```

**Cause:** Level exceeds max level

**Solution:** Increase max level:
```bash
/evo mine setMaxLvl <area> 10
```

Or use a lower level number.

---

### **Issue: "Percentage must be 1-100"**

**Error Message:**
```
Percentage must be greater than 0 and less than or equal to 100.
```

**Cause:** Invalid percentage value

**Solution:** Use value between 1-100:
```bash
/evo mine addBlock <area> 1 50  # Valid
/evo mine addBlock <area> 1 0   # Invalid (too low)
/evo mine addBlock <area> 1 150 # Invalid (too high)
```

---

## 🎭 NPC Issues

### **Issue: NPC linking fails**

**Error Message:**
```
Please right-click on the NPC...
(Right-click does nothing)
```

**Solutions:**
1. ✅ Make sure Citizens plugin is installed
2. ✅ Make sure NPC exists (it must be a Citizens NPC)
3. ✅ Right-click close to the NPC (not from far away)
4. ✅ Check NPC is not protected/locked

---

### **Issue: NPC upgrade doesn't work**

**Problem:** Right-clicking NPC doesn't upgrade mine

**Solutions:**
1. ✅ Make sure NPC is linked: `/evo mine setNpc <area>`
2. ✅ Check player has required items
3. ✅ Check mine isn't at max level already

---

## 📊 PlaceholderAPI Issues

### **Issue: Placeholders show as `null`**

**Error Message:**
```
%evomine_clvl_diamondMine% shows as blank
```

**Solutions:**
1. ✅ Check mine name spelling (case-sensitive!)
2. ✅ Make sure PlaceholderAPI is installed: `/papi info`
3. ✅ Mine must exist: `/evo mine listArea`
4. ✅ Restart server if just added plugin

---

### **Issue: PlaceholderAPI not working**

**Error Message:**
```
PlaceholderAPI not found
```

**Solution:** Install PlaceholderAPI:
- [Download PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
- Place in `/plugins/`
- Restart server

---

## 🔄 Config Reload Issues

### **Issue: `/evo reload` causes error**

**Error Message:**
```
[ERROR] Failed to reload configuration
```

**Solutions:**
1. ✅ Check YAML syntax in config files
2. ✅ Check file indentation (2 spaces per level)
3. ✅ Check for duplicate entries
4. ✅ Verify no special characters in mine names

---

### **Issue: Config file corrupted**

**Symptom:** Random errors after editing config

**Solutions:**
1. ✅ Restore from backup (if available)
2. ✅ Delete file and let plugin regenerate:
   ```bash
   rm plugins/Evolution_Mine/config.yml
   /reload
   ```
3. ✅ Check for YAML syntax errors online

---

## 💾 Data Loss Issues

### **Issue: Mine data disappeared**

**Solutions:**
1. ✅ Check `areas.yml` file exists
2. ✅ Restore from backup
3. ✅ Make sure plugin saved changes: `/evo reload`

**Prevention:**
- Regular backups: `cp plugins/Evolution_Mine/ backup/`
- Use version control (Git)
- Monitor console for errors

---

## 📈 Performance Issues

### **Issue: Server lagging with mines**

**Solutions:**
1. ✅ Reduce number of mines
2. ✅ Increase regeneration delay:
   ```bash
   /evo mine setDelay <area> 600
   ```
3. ✅ Use static mines (not dynamic)
4. ✅ Check other plugins for conflicts

---

### **Issue: Server crashes when regen**

**Solutions:**
1. ✅ Check WorldGuard region is valid
2. ✅ Check pos1/pos2 are correct: `/evo mine listArea`
3. ✅ Reduce mine size (smaller region)
4. ✅ Increase server RAM: `-Xmx4G`

---

## 🐛 Debug Mode

Enable debug for detailed console output:

**Edit `config.yml`:**
```yaml
debug: true
```

Then `/evo reload`

This will show more detailed errors in console!

---

## 🆘 Getting Help

**Still stuck?**

1. ✅ Check [FAQ](FAQ) page
2. ✅ Check [Commands](Commands) page
3. ✅ Read [Setup Guide](Setup-Guide)
4. ✅ Check [Placeholders](Placeholders) guide
5. ✅ Report issue on GitHub

---

[← Back to Home](Home)