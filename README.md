# 🧠 Gemini AI Tab Organizer

A zero-configuration, privacy-first browser extension that categorizes, clusters, and declutters active browser tabs using on-device AI based on contextual similarity.

## ✨ Features
* **Zero-Setup AI Clustering:** Automatically analyzes open tabs and groups them into clean Chrome tab groups instantly—no API keys or accounts required.
* **On-Device & Privacy-First:** Powered by client-side intelligence (Gemini Nano / local clustering); your browsing history and URLs never leave your machine.
* **One-Click Workspace Cleanup:** Reorganizes messy windows into clear, labeled, and color-coded tab groups with zero manual dragging.
* **Low Overhead:** Operates asynchronously with minimal CPU/RAM usage to ensure smooth browser performance.

## 🛠️ Tech Stack
* **Architecture:** Chrome Built-in AI (Prompt API) / On-Device ML Logic
* **Extension APIs:** `chrome.tabs`, `chrome.tabGroups`, `chrome.storage`
* **Frontend:** Vanilla JavaScript (ES6+), HTML5, CSS3
* **Runtime:** Web Extensions API (Manifest V3)

## 🚀 Getting Started
1. Clone this repository to your local machine.
2. Open Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer Mode** using the toggle in the top-right corner.
4. Click **Load Unpacked** and select the extension root directory.
5. Click the extension icon in your toolbar to instantly cluster your open tabs!

Ensure that Gemini Nano is locally enabled on the browser in Chrome developer settings.
