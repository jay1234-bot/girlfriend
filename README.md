# Surprise Website 💌

This is a beautiful, interactive surprise website created in Node.js.

## 🚀 How to Upload to GitHub

1. Go to [GitHub](https://github.com/) and log in (or create an account).
2. Click the **+** icon in the top right corner and select **New repository**.
3. Name your repository (e.g., `girlfriend-surprise`), leave it Public (or Private), and click **Create repository**.
4. Upload your files:
   - On the new repository page, click **"uploading an existing file"**.
   - Drag and drop ALL the files from your folder (`index.html`, `server.js`, `package.json`, and all your `image.png`, `pol1.png` images, as well as the `public` folder).
   - Click **Commit changes**.

## 🌍 How to Deploy on Vercel (For Free)

Because this website uses an Express.js server (`server.js`) to serve the files and images, deploying to Vercel requires a tiny configuration file so Vercel knows how to run your Node.js server. 

### Step 1: Create `vercel.json`
Before uploading to GitHub, create a new file in your project folder named exactly `vercel.json` and paste this inside:

```json
{
  "version": 2,
  "builds": [
    {
      "src": "server.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "server.js"
    }
  ]
}
```
*(Make sure you include this file when you upload to GitHub!)*

### Step 2: Deploy on Vercel
1. Go to [Vercel](https://vercel.com/) and sign up with your GitHub account.
2. Click **Add New** -> **Project**.
3. You will see a list of your GitHub repositories. Find the one you just created (`girlfriend-surprise`) and click **Import**.
4. In the configuration screen, leave everything as default and just click **Deploy**.
5. Wait a minute or two, and Vercel will give you a live URL (e.g., `https://girlfriend-surprise.vercel.app`) that you can share with your girlfriend!

---
**💡 Tip for an even easier deployment:**
If you don't want to deal with `vercel.json` and Node.js servers, you can simply move all your images into a folder named `images` inside your `public` folder, and then ONLY upload the `public` folder to GitHub. Then Vercel will host it automatically as a static website without needing `server.js` at all!
