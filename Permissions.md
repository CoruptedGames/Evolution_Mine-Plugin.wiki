# 🔐 Permissions

Evolution Mine uses a simple permission system for admin control.

---

## 📋 Permission List

### **Main Admin Permission**

| Permission | Description | Default |
|---|---|---|
| `evomine.admin` | Access to ALL admin commands | OP only |

---

## 🎯 What `evomine.admin` Allows

With `evomine.admin` permission, players can use:

✅ `/evo` - Show info  
✅ `/evo help` - View help menu  
✅ `/evo guide` - View setup guide  
✅ `/evo reload` - Reload configs  
✅ `/evo mine setArea` - Create mines  
✅ `/evo mine setPos1/2` - Set positions  
✅ `/evo mine setMaxLvl` - Set levels  
✅ `/evo mine setItem` - Set currency  
✅ `/evo mine setDelay` - Set regeneration  
✅ `/evo mine setloctp` - Set teleport  
✅ `/evo mine settype` - Set mine type  
✅ `/evo mine addBlock` - Add ore blocks  
✅ `/evo mine setReq` - Set requirements  
✅ `/evo mine setNpc` - Link NPC  
✅ `/evo mine linkArea/unlinkArea` - Link areas  
✅ `/evo mine listArea` - List mines  
✅ `/evo mine removeArea` - Delete mines  

---

## 🛠️ How to Grant Permissions

### **Using LuckPerms (Recommended)**

**Grant to single user:**
```bash
/lp user <username> permission set evomine.admin true
```

**Grant to group:**
```bash
/lp group <groupname> permission set evomine.admin true
```

**Example:**
```bash
/lp group admin permission set evomine.admin true
/lp user Amit4411 permission set evomine.admin true
```

---

### **Using EssentialsX**

Edit `/plugins/EssentialsX/groups.yml`:

```yaml
admin:
  permissions:
    - evomine.admin
```

---

### **Using PermissionsEx**

```bash
/pex user <username> add evomine.admin
/pex group <groupname> add evomine.admin
```

---

### **Using Default Bukkit Permissions**

Edit `server.properties`:

```properties
ops=Amit4411,Player2,Player3
```

All OPs automatically get `evomine.admin`

---

## 👥 Permission Setup Examples

### **Setup 1: Admins Only**

```bash
/lp group admin permission set evomine.admin true
```

Only admins can create and manage mines.

---

### **Setup 2: Admins + Builders**

```bash
/lp group admin permission set evomine.admin true
/lp group builder permission set evomine.admin true
```

Both groups can manage mines.

---

### **Setup 3: Op-Only (Simple)**

Just give `/op` to admins. They automatically get all permissions.

---

## 🔍 Check Permissions In-Game

**See if you have permission:**
```bash
/evo help
```

If you see the help menu, you have `evomine.admin`.

If you see "This command can only be run by operators", you don't have permission.

---

## 📝 Notes

- ⚠️ Only players with `evomine.admin` can use commands
- ⚠️ Non-admins cannot create, edit, or delete mines
- ⚠️ Regular players cannot run `/evo` commands
- ✅ Permission updates take effect immediately (no restart needed)

---

## 🚀 Next Steps

- [⚡ Setup Guide](Setup-Guide) - Start creating mines
- [📋 Commands](Commands) - Learn all commands
- [⚙️ Configuration](Configuration) - Advanced settings

---

[← Back to Home](Home)