# React Native WebView App

This is a simple React Native app built with Expo that wraps a website in a native WebView.

## Features
- Full-screen WebView
- Loading indicator while the page is fetching
- Safe area handling for modern devices

## Getting Started

1. **Change the Website URL**:
   Open [App.js](App.js) and update the `WEBSITE_URL` constant with your website's URL:
   ```javascript
   const WEBSITE_URL = 'https://your-website.com';
   ```

2. **Run the App**:
   You can run this app using Expo Go on your physical device or an emulator.
   
   ```bash
   npm start
   ```
   
   Follow the instructions in the terminal to open the app on Android or iOS.

## Project Structure
- [App.js](App.js): Main application entry point containing the WebView logic.
- [package.json](package.json): Project dependencies and scripts.
- [.github/copilot-instructions.md](.github/copilot-instructions.md): Project-specific instructions for GitHub Copilot.