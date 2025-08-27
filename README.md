# File Browser (Custom Build by Mashrafe)

A simple, self-hosted file manager that provides a web interface to manage files and folders.  
This is my customized version of File Browser.

---

## ✨ Features
- Clean web UI for managing files
- Upload, download, edit, delete, copy and move files
- User management with role-based permissions
- Configurable branding and settings
- Runs easily on TrueNAS SCALE with Docker or Helm Chart

---

## 🚀 Installation (TrueNAS SCALE)
1. Add my custom catalog repo in **Apps → Manage Catalogs**:
   ```
   https://github.com/Mashrafe/Mashrafe-catalog
   ```
2. Deploy **File Browser** app from the catalog.
3. Mount your dataset to `/srv` (data), `/config` (settings), and `/database` (db).
4. First login:
   - Username: `admin`
   - Password: (check container logs)

---

## 📂 Repository Structure
- `charts/filebrowser` → Helm chart for TrueNAS SCALE
- `source/` → File Browser customized source code

---

## 🧑‍💻 Maintainer
**Mashrafe**  
📧 Email: [abdullahmashrafe@gmail.com](mailto:abdullahmashrafe@gmail.com)  
🌐 GitHub: [https://github.com/Mashrafe](https://github.com/Mashrafe)

---

## 📜 License
This repository is published for my personal deployment and branding.  
