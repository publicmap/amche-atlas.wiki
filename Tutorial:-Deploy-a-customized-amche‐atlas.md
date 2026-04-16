# Customizing Amche Atlas

> **You don't need to be a programmer to do this.** This guide walks you through creating your own customized version of the [amche-atlas](https://github.com/publicmap/amche-atlas) map platform and publishing it live on the internet — for free.

---

## What is amche-atlas?

Amche Atlas is a free, open-source interactive map platform built for exploring local spatial data — land use zones, ward boundaries, roads, environmental layers, and more. It runs entirely in a web browser and is designed to be easy to set up, customize, and share.

The live version is at **[amche.in](https://amche.in/)**.

---

## What you will end up with

By the end of this guide you will have:
- Your own copy of the atlas, customized to your needs
- A live public URL at `https://<your_github_username>.github.io/amche-atlas` or your own custom domain

---

## Part 1 — Build a customized atlas for local testing

This part lets you preview your changes on your own computer before publishing them.

### Step 1 — Download and install Google Antigravity

Google Antigravity is a free AI-powered coding tool made by Google. It can read your project, run terminal commands, and make changes using plain English instructions — no coding experience needed.

1. Go to **[antigravity.google](https://antigravity.google/)** and download the app for your operating system (Mac, Windows, or Linux)
2. Install it and sign in with your Google account
3. When prompted to choose a mode, select **Agent-assisted development** — this keeps you in control while letting the AI do the work

---

### Step 2 — Setup Mapbox account for Map APIs

1. Signup for a free account on www.mapbox.com . A credit card may be required but will be charged only if usage exceeds 100k hits/month
2. Activate account and login
3. Copy your **MAPBOX_ACCESS_TOKEN** and paste it in the prompt in step 2

---

### Step 3 — Use one prompt to set everything up and customize

Open Google Antigravity and start a **new empty workspace** (you don't need to open any folder first — the agent will handle cloning the project). Then paste the following prompt into the **Agent** panel, filling in the parts marked in `[SQUARE BRACKETS]`:

```
- The name of my atlas is [My Awesome Map Atlas] and is focused on [My Awesome Neighbourhood/Hometown/Country Name]
- My MAPBOX_ACCESS_TOKEN is [MAPBOX_ACCESS_TOKEN]

I am a total n00b with coding and do not know what html is or what it means to deploy a site. Please help me set up and customize the amche-atlas project from scratch. Here are all the steps I need you to complete, one by one:

SETUP:
1. Check if Node.js is installed by running `node -v` or `nvm -v` in the terminal. If it is not installed or gives an error, download and install the LTS version from https://nodejs.org and verify it works.
2. Clone the amche-atlas repository from https://github.com/publicmap/amche-atlas into a new folder called "amche-atlas" on my Desktop (or home directory if Desktop is not available).
3. Update the 
4. Open a terminal in that folder, run `npm install` to install dependencies, then run `npm start` to launch the local preview server.
5. Confirm the site is running by opening http://localhost:4035 in the browser.

CUSTOMIZATIONS:
5. Update the map title and site name index.html along with any other relevant changes
6. Set the default map view to center in config/index.atlas.json
7. Create a new config/<name>.atlas.json with relevant vector and raster layers. See https://indianopenmaps.com/ for map source for India
8. Add the new atlas to the top of the atlases list in config/index.atlas.json

After each customization step, reload the browser preview at http://localhost:4035 to verify the change looks correct before moving to the next step.

If anything goes wrong at any step, stop and explain what happened before continuing.
```

> **Tips for best results:**
> - Watch Antigravity for prompts to give it permission to run commands on your local system. This is will be blue color `Yes`|`Accept` buttons
> - Fill in your actual location details before sending — the more specific you are, the better the result
> - The agent will ask for your approval before running terminal commands — review each one and click **Allow** if it looks right
> - If a step fails, just tell the agent: *"That didn't work, here is the error: [paste error message]. Please try a different approach."*
> - If a customization looks wrong, say: *"Please revert that last change and try again"*
> - Once `npm start` is running, you can reload **`http://localhost:4035`** in your browser at any time to preview the latest version

---

## Part 2 — Deploy your customized atlas using GitHub Pages

Once you are happy with your changes locally, these steps will publish your atlas as a live website — for free.

### Step 1 — Sign up and log in to GitHub

Go to **[[github.com](https://github.com/)](https://github.com)** and create a free account if you don't already have one. Your username will become part of your site's URL, so choose something you like.

---

### Step 2 — Fork amche-atlas

"Forking" means creating your own personal copy of the project on GitHub.

1. Go to **[[github.com/publicmap/amche-atlas/fork](https://github.com/publicmap/amche-atlas/fork)](https://github.com/publicmap/amche-atlas/fork)**
2. Make sure **Owner** is set to your own GitHub username
3. Leave the repository name as `amche-atlas` (or rename it if you prefer)
4. Click **Create fork**

You now have your own copy of amche-atlas at `github.com/<your_username>/amche-atlas`.

---

### Step 3 — Upload your customized files

1. In your forked repository on GitHub, navigate to each file you changed locally
2. Click the file name, then click the **pencil icon** (✏️) to edit, or drag and drop files from your computer to upload them
3. After each change, scroll down and click **Commit changes**

> Alternatively, if you are comfortable with Git, you can push all your changes at once using the terminal.

---

### Step 4 — Enable GitHub Pages

This is what turns your repository into a live website.

1. In your forked repository, click the **Settings** tab (top right area of the page)
2. In the left sidebar, scroll down and click **Pages**
3. Under **"Build and deployment"**, set **Source** to `Deploy from a branch`
4. Under **Branch**, select `main` from the dropdown, leave the folder as `/ (root)`, and click **Save**

GitHub will now build and deploy your site. This takes about 1–2 minutes.

---

### Step 5 — Visit your live site 🎉

Your atlas is now live at:

```
https://<your_github_username>.github.io/amche-atlas
```

> Replace `<your_github_username>` with your actual GitHub username. For example, if your username is `ramesh123`, your site will be at `https://ramesh123.github.io/amche-atlas`.

Any time you commit a change to the `main` branch of your fork, the live site will automatically update within a minute or two.

---

## Troubleshooting

**The site shows a blank page or 404 error**
Wait 2–3 minutes after enabling Pages and try again. If it still doesn't work, go to **Settings → Pages** and confirm the branch is set to `main`.

**Node.js installation fails or `npm` is not recognized**
Tell the Antigravity agent: *"Node.js installation failed. I am on [Windows/Mac/Linux]. Please help me install it manually and verify it works."* On Windows, it may also help to tell the agent: *"Please run `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned -Force` in the terminal and try again."*

**The AI made a change that broke something**
In the Antigravity agent panel, type: *"Please revert the last change"* — or close and reopen the folder to start fresh from your last saved state.

**I want to add a new data layer**
Ask the Antigravity agent: *"I want to add a new GeoJSON layer to the map from this URL: [paste your URL]. Please add it to the layer config with the name [layer name]."*

---

## Next steps

- 📌 Share your live URL with your community
- 🗺️ Explore the `/data` folder to understand how custom datasets are added
- 🐛 Found a bug or want a new feature? [[Open an issue](https://github.com/publicmap/amche-atlas/issues)](https://github.com/publicmap/amche-atlas/issues) on the main project
- 🤝 Want to contribute back? Submit a pull request to `publicmap/amche-atlas`