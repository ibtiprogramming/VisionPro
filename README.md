# 📸 VisionPro

> **A fully functional, browser-based camera and media application built from scratch.**

VisionPro is a lightweight, high-performance web app that turns your browser into a powerful media studio. Built entirely with vanilla HTML, CSS, and JavaScript, it requires no installations, no back-end servers, and no external libraries. It just works.

## ✨ Features

- **📷 Live Camera Feed:** Connects seamlessly to your device's webcam.
- **📸 Instant Snapshots:** Captures high-quality images and saves them to the in-app gallery.
- **🎥 Video Recording:** Records live video (with audio) directly in the browser.
- **🔍 Full-Screen Viewer:** Click any photo or video to view it in a sleek, dark-mode modal.
- **💾 Download & Save:** Save your photos (`.png`) and videos (`.webm`) directly to your device.
- **📋 Copy to Clipboard:** Copy images instantly to paste them into chats or docs.
- **🗑️ Delete & Delete All:** Clean up individual files or wipe the entire gallery with one click.
- **🎨 Custom UI:** Features a custom glowing "VP" logo and a beautiful glassmorphism design.

## 🛠️ Tech Stack

- **HTML5:** Semantic structure and MediaDevices API.
- **CSS3:** Flexbox, CSS variables, glassmorphism (blur effects), and custom keyframe animations.
- **Vanilla JavaScript:** 
  - `navigator.mediaDevices.getUserMedia` for camera/mic access.
  - `MediaRecorder` API for video capture.
  - `Canvas API` for taking snapshots.
  - `Clipboard API` for copying images.

## 🚀 How to Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/VisionPro.git
