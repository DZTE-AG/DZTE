# DZTE

**DayZ Types Editor — Desktop Edition**

DZTE is a lightweight desktop tool for organizing, viewing, and structuring `types.xml` data for DayZ servers. It is designed for offline use with optional internet connectivity for update notifications.

---

## ⚠ Status

**DZTE is currently in testing mode.**

- Features are still being refined  
- Structure and storage architecture may evolve  
- Breaking changes are possible between versions during testing  

This is not yet a finalized production release.

---

## 🚀 What DZTE Does

- Upload and parse `types.xml`
- Organize classnames by category
- View and inspect item blocks
- Modify internal mappings
- Manage settings and custom overrides
- Backup and restore local application data

---

## 💾 Storage Model

All data is saved locally.

- Data is stored per Windows user account  
- No cloud syncing  
- No shared databases  
- No external data transmission  
- No remote tracking  

Each user’s data remains isolated on their own machine.

If multiple people use DZTE on different computers, their data does not affect each other.

---

## 🔄 Updates

DZTE can check GitHub Releases for newer versions when connected to the internet.

- No automatic installation  
- No forced updates  
- Manual download and replacement required  

To receive update notifications:

- Connect to the internet  
- The app compares its version against the latest GitHub release  

If a newer version exists, the app will show an update banner.

---

## 🛠 Installation

1. Download the latest release ZIP from GitHub  
2. Extract the folder  
3. Run:

```bash
npm install
npm run dev
