# 🧠 Gemini AI Tab Organizer

An intelligent browser extension that categorizes, clusters, and declutters active browser tabs using Google's Gemini API based on contextual similarity.

## ✨ Features
* **Contextual Tab Clustering:** Uses Gemini API to evaluate active open tabs and automatically group them by topic or project.
* **One-Click Cleanup:** Reorganizes disorganized browser windows into clean, labeled Chrome tab groups instantly.
* **Low System Overhead:** Executes classification asynchronously to maintain smooth workspace navigation.
* **Privacy-Focused:** Processes tab metadata on-demand without persistent tracking or background data logging.

## 🛠️ Tech Stack
* **AI Integration:** Google Gemini REST API
* **Extension APIs:** `chrome.tabs`, `chrome.tabGroups`, `chrome.storage`
* **Frontend:** JavaScript (ES6+), HTML5, CSS3
* **Runtime:** Web Extensions API (Manifest V3)

## 🚀 Getting Started
1. Clone this repository to your local machine.
2. Open Chrome and navigate to `chrome://extensions/` with **Developer Mode** enabled.
3. Click **Load Unpacked** and select the project directory.
4. Click the extension icon and enter your **Gemini API Key** under Settings.
5. Open the extension as usual on Chrome.
