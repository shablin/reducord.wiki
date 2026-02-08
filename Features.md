Reducord is designed to be a comprehensive toolkit for Discord optimization. Below is a detailed breakdown of current and upcoming features.

## ✅ Currently Available (v0.1.0)

### 🧹 Deep Cache Cleanup
Discord tends to hoard hundreds of megabytes of temporary data. Reducord targets specific directories that are safe to clear:
* **GPU Cache:** Clears hardware-accelerated shaders and temporary image buffers.
* **IndexDB:** Safely removes localized database fragments that can slow down message loading.
* **Local Storage:** Wipes temporary session data without logging you out of your account.

### 🛡️ Process Safety Lock
To prevent file corruption, Reducord's engine includes a "Safety Guard":
* **Active Detection:** Automatically checks if Discord processes are running.
* **Write Protection:** Disables cleaning actions until Discord is fully closed, ensuring your data remains intact.

### 📊 Real-time Diagnostics
* **Live Logging:** Every file operation is displayed in a color-coded log window.
* **Status Indicators:** Instantly see if Discord is detected, running, or ready for optimization.

## 🚧 Coming Soon (In Development)

### ⚡ Process Priority Booster
* **Goal:** Set Discord's CPU priority to "High" or "Above Normal" automatically.
* **Benefit:** Reduces voice lag and improves streaming stability during heavy gaming sessions.

### 📜 Log Eraser
* **Goal:** Identify and delete Discord's internal text logs (`.log` and `.txt`) that accumulate over time in the AppData folder.

### 📦 Version Manager
* **Goal:** Detect old versions of Discord left behind after updates. 
* **Benefit:** Reclaim disk space by deleting outdated `.exe` and resource folders from previous installations.

## 🎨 User Interface
Reducord features a custom UI built for efficiency:
* **DirectX 11 Backend:** Low CPU usage and smooth animations.
* **Dark Mode by Default:** Easy on the eyes for late-night sessions.
* **Zero Console Window:** Runs as a pure Windows application with no distracting CMD windows.

---
[Back to Home](Home) | [Installation Guide](Installation)