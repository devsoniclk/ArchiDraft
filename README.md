<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1ukh3X948iwpMNyish7JCq-dt9tAH1pSJ

## Run Locally

**Prerequisites:**  Node.js


1. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/devsoniclk/ArchiDraft.git
   cd ArchiDraft
   npm install
   ```
2. Create a file named `.env.local` in the project folder with your Gemini API key:
   ```bash
   GEMINI_API_KEY=your-key-here
   ```
   `.env.local` is already in `.gitignore`, so it stays out of commits.
3. Run the app:
   `npm run dev`

## Before you deploy

`vite.config.ts` copies `GEMINI_API_KEY` into the JavaScript bundle at build time, so anyone who opens a deployed build can read the key in their browser. That is fine on your own machine. For a public deployment, use a key with tight quota limits, or move the Gemini calls behind a small server that holds the key.
