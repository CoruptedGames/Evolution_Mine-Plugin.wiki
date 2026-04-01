# ❓ FAQ (Frequently Asked Questions)

Common questions about Evolution Mine answered!

---

## ⛏️ Basic Questions

### **Q: What is Evolution Mine?**

A: Evolution Mine is a Minecraft plugin that lets server admins create customizable mine areas with progressive upgrade levels. Players mine ore, collect items, upgrade mines, and unlock better ores!

---

### **Q: What servers can use this plugin?**

A: Perfect for:
- Prison servers ⭐⭐⭐⭐⭐
- Economy servers ⭐⭐⭐⭐⭐
- Skyblock servers ⭐⭐⭐⭐
- RPG servers ⭐⭐⭐⭐
- Survival servers ⭐⭐⭐
- Any custom gamemode

---

### **Q: Do I need dependencies?**

A: Yes, you need:
1. Citizens (for NPCs)
2. WorldEdit (for regions)
3. WorldGuard (for protection)
4. PlaceholderAPI (for placeholders)

All are free!

---

### **Q: Can I have unlimited mines?**

A: Yes! Create as many mines as you want:
```bash
/evo mine setArea mine1
/evo mine setArea mine2
/evo mine setArea mine3
```

---

### **Q: Is the plugin updated for latest Minecraft?**

A: Yes! Built for **Paper 1.21** and tested on **Paper 1.21.1.1**

---

## 🎮 Gameplay Questions

### **Q: How do players upgrade mines?**

A: 
1. Player mines ore and collects items
2. Player gathers required number of items
3. Player uses NPC or command to upgrade
4. Mine level increases
5. Better ore spawns on next regeneration

---

### **Q: Can I have different items per mine?**

A: Yes! Each mine has its own upgrade currency:
```bash
# Mine 1 uses emeralds
/evo mine setItem mine1   (hold emerald)

# Mine 2 uses diamonds
/evo mine setItem mine2   (hold diamond)
```

---

### **Q: Can I change block percentages after setup?**

A: Yes, just add blocks again with new percentages:
```bash
# Override previous percentage
/evo mine addBlock diamondMine 2 80
```

---

### **Q: Do percentages need to add up to 100?**

A: No! They can be:
- **Less than 100%:** Some empty space
- **More than 100%:** Weighted randomization
- **Exactly 100%:** Perfect distribution (recommended)

---

### **Q: Can mines be in different worlds?**

A: Yes! Set positions in any world:
```bash
# In world "world"
/evo mine setPos1 mine1

# In world "nether"
/evo mine setPos1 mine2
```

---

### **Q: What happens when ore is not fully mined?**

A: Mine still regenerates on the timer, replacing unmined blocks too.

---

### **Q: Can multiple players mine at same time?**

A: Yes! Multiple players can mine from the same mine simultaneously.

---

### **Q: What if player is in mine during regeneration?**

A: They're teleported to safe height (set with `/evo mine setloctp`) to prevent suffocation.

---

## ⚙️ Configuration Questions

### **Q: How often should mines regenerate?**

A: Recommended values:
- **60 seconds:** Very fast (busy servers)
- **300 seconds (5 min):** Balanced (recommended)
- **600 seconds (10 min):** Moderate
- **1800 seconds (30 min):** Slow progression

---

### **Q: Can I change delay after creation?**

A: Yes, anytime:
```bash
/evo mine setDelay diamondMine 600
```

---

### **Q: What's the difference between static and dynamic?**

A:
- **Static:** Mine shape stays same, only blocks change
- **Dynamic:** Mine expands upward or contracts downward

**Most servers use static!**

---

### **Q: Can I link mines together?**

A: Yes, create parent-child hierarchies:
```bash
/evo mine linkArea parentMine childMine
```

---

### **Q: Can I set different max levels per mine?**

A: Yes! Each mine can have different max levels:
```bash
/evo mine setMaxLvl mine1 5   (5 levels)
/evo mine setMaxLvl mine2 10  (10 levels)
/evo mine setMaxLvl mine3 20  (20 levels)
```

---

### **Q: How many levels should I create?**

A: Recommended: **5-10 levels**
- Too few (1-3): Not engaging
- Too many (20+): Takes too long to progress
- Just right (5-10): Good progression feeling

---

## 💰 Economy Questions

### **Q: Can I use custom items as currency?**

A: Yes! Any Minecraft item works as upgrade currency:
```bash
# Hold custom token/coin item
/evo mine setItem mine1
```

---

### **Q: Can I give players items/money when they upgrade?**

A: Not built-in to Evolution Mine, but you can:
- Use CommandLink plugin to run commands
- Create custom plugin integration
- Use economy plugins like Vault

---

### **Q: Does this integrate with economy plugins?**

A: Not directly, but works great with:
- **ShopGUI+** (sell ore for money)
- **EssentialsX** (player economy)
- **CMI** (economy commands)
- Any economy plugin

**Recommended setup:**
```
Mining ore → ShopGUI+ sells it → Player gets money
Player gets enough money → Upgrades mine
```

---

### **Q: Can I make mining more profitable at higher levels?**

A: Yes! Better ores are worth more naturally:
```
Level 1: Stone (1 emerald)
Level 2: Coal (2 emeralds)
Level 3: Iron (5 emeralds)
Level 5: Diamond (50 emeralds)
```

---

## 👥 Permission Questions

### **Q: Can regular players use admin commands?**

A: No, only players with `evomine.admin` permission:
```bash
/lp user player permission set evomine.admin true
```

---

### **Q: How do I restrict mine access by rank?**

A: Use WorldGuard:
```bash
/rg flag mineName deny-all true
```

Or link mines to specific rank areas.

---

### **Q: Can I make donator-only mines?**

A: Yes, using WorldGuard + permission groups:
1. Create mine
2. Set WorldGuard region
3. Give permission to donators only

---

## 🧩 Placeholder Questions

### **Q: How do I display mine level on scoreboard?**

A: Use the placeholder:
```
%evomine_clvl_diamondMine%
```

In your scoreboard plugin config.

---

### **Q: Can I show items needed to upgrade?**

A: Yes! Use placeholder:
```
%evomine_required_diamondMine%
```

Shows: "50" (if player needs 50 items)

---

### **Q: What placeholders are available?**

A: 9 total placeholders:
- `%evomine_havedonated_<area>%` - Items donated
- `%evomine_required_<area>%` - Items needed
- `%evomine_clvl_<area>%` - Current level
- `%evomine_pos1x/y/z_<area>%` - Corner 1 coordinates
- `%evomine_pos2x/y/z_<area>%` - Corner 2 coordinates

See [Placeholders](Placeholders) page for full details.

---

### **Q: Do placeholders update in real-time?**

A: Yes! Placeholders refresh when data changes.

---

### **Q: Can I use placeholders in chat?**

A: Yes, with chat plugins like:
- DeluxeChat
- LitChat
- Any PlaceholderAPI-compatible plugin

---

## 🔧 Setup Questions

### **Q: How long does setup take?**

A: **Simple mine:** 5-10 minutes
- Create area
- Set positions
- Set level/currency
- Add blocks
- Set delay

**Full setup with NPC:** 15-20 minutes

---

### **Q: Can I copy a mine configuration?**

A: Not directly, but you can:
1. Edit `areas.yml` manually
2. Copy-paste mine entry
3. Rename and adjust

---

### **Q: What if I make a mistake in setup?**

A: No problem! You can:
- Delete and recreate: `/evo mine removeArea <name>`
- Edit areas.yml manually
- Change any setting anytime

---

### **Q: Do I need to restart server after creating mines?**

A: No! Changes take effect immediately:
```bash
/evo reload
```

---

## 🐛 Common Mistakes

### **Q: I created mine but `/evo mine addBlock` fails**

A: You forgot to set max level first!
```bash
/evo mine setMaxLvl diamondMine 5
```

Then add blocks.

---

### **Q: Blocks won't spawn at my mine**

A: Check:
1. ✅ Positions are set correctly
2. ✅ Blocks are added for current level
3. ✅ Delay is set
4. ✅ Mine regenerated at least once
5. ✅ Check console for errors

---

### **Q: Players can't upgrade the mine**

A: Check:
1. ✅ Player has enough items
2. ✅ Requirements are set for that level
3. ✅ Mine isn't at max level
4. ✅ NPC is linked (if using NPC)

---

### **Q: Players suffocate in blocks**

A: Set teleport location:
```bash
/evo mine setloctp diamondMine
```

(Stand on top of mine first)

---

## 📊 Advanced Questions

### **Q: Can I create mines with custom shapes?**

A: No, only cuboid (box) shapes. But you can:
- Create multiple small mines
- Link them together
- Create complex structure

---

### **Q: Can I make mines that rotate/change?**

A: Yes, use dynamic mines:
```bash
/evo mine settype diamondMine dynamic up 3
```

Expands upward 3 layers each reset.

---

### **Q: Can I integrate with other plugins?**

A: Yes! It integrates with:
- Citizens (NPCs)
- WorldEdit (regions)
- WorldGuard (protection)
- PlaceholderAPI (placeholders)
- Economy plugins (selling ore)

---

### **Q: Is there an API for developers?**

A: Check the plugin repository on GitHub for developer documentation.

---

## 🚀 Performance Questions

### **Q: Will many mines lag the server?**

A: Not usually! But depends on:
- Number of mines (100+ might lag)
- Regeneration frequency
- Server hardware
- Other plugins

**Optimization tips:**
- Use longer regeneration delays
- Keep mines reasonably sized
- Use static mines (not dynamic)

---

### **Q: How many players can use one mine?**

A: Unlimited! But consider:
- Ore availability
- Server load
- Player experience

**Recommendation:** 1 mine per 20-30 players

---

## 📞 Getting More Help

### **Q: Where do I report bugs?**

A: Report on GitHub:
[GitHub Issues](https://github.com/Amit4411/evolution-mine/issues)

---

### **Q: Where do I request features?**

A: Create GitHub issue with:
- Feature description
- Use case
- Expected behavior

---

### **Q: Is there a Discord for support?**

A: Check GitHub repository for community links.

---

### **Q: Can I donate or support the plugin?**

A: Check GitHub repository for sponsorship options.

---

## ✅ Quick Checklist

**Before going live, verify:**

- [ ] All dependencies installed
- [ ] Plugin loads without errors
- [ ] Mines created and configured
- [ ] Blocks spawn at correct levels
- [ ] Regeneration working
- [ ] Teleport location set
- [ ] Permissions configured
- [ ] NPCs linked (if using)
- [ ] Placeholders working
- [ ] Tested with players

---

## 🎯 Need More Help?

1. ✅ Read [Setup Guide](Setup-Guide)
2. ✅ Check [Troubleshooting](Troubleshooting)
3. ✅ Review [Commands](Commands)
4. ✅ Check [Configuration](Configuration)
5. ✅ Report issue on GitHub

---

[← Back to Home](Home)