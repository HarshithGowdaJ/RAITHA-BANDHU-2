
# How to Deploy Raitha Bandhu to Vercel

### Step 1: Upload to GitHub
Create a new repository on GitHub and push all your files (including the newly added `package.json` and `vite.config.ts`).

### Step 2: Import to Vercel
1. Log in to [Vercel](https://vercel.com).
2. Click **Add New...** -> **Project**.
3. Select your GitHub repository.

### Step 3: Configure Environment Variables
1. In the **Configure Project** screen, find the **Environment Variables** section.
2. Add a new variable:
   - **Key**: `API_KEY`
   - **Value**: 'AIzaSyD0TlVztSqh6jtts6_NHL6AUgLAZeqoM8I'
3. Click **Add**.

### Step 4: Framework Settings
1. Ensure the **Framework Preset** is set to **Vite**.
2. Click **Deploy**.

### Step 5: Troubleshooting
If the deployment fails or "process.env is not defined" appears, verify that you added the `API_KEY` in the Vercel project settings under the "Environment Variables" tab and redeployed.
