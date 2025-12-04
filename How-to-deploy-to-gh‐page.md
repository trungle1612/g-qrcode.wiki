Deploying a React application built with Vite to GitHub Pages involves a few key steps: Create a Vite React App.
If you haven't already, create your React project using Vite:
Code

    npm create vite@latest my-react-app --template react
    cd my-react-app
    npm install
Initialize Git and Create a GitHub Repository:
Initialize a Git repository in your project and push it to a new, empty GitHub repository.
Code

    git init
    git add .
    git commit -m "Initial commit"
    git branch -M main
    git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO_NAME>.git
    git push -u origin main
Configure vite.config.js.
Set the base property in your vite.config.js file to the name of your GitHub repository, prefixed with a slash.
JavaScript

    // vite.config.js
    import { defineConfig } from 'vite';
    import react from '@vitejs/plugin-react';

    export default defineConfig({
      plugins: [react()],
      base: '/<YOUR_REPO_NAME>/', // Replace with your repository name
    });
Install gh-pages (Optional, but recommended for simplicity):
Install the gh-pages package as a dev dependency to automate the deployment process.
Code

    npm install gh-pages --save-dev
Update package.json.
Add a homepage property and predeploy and deploy scripts to your package.json.
Code

    {
      "name": "my-react-app",
      "homepage": "https://<YOUR_USERNAME>.github.io/<YOUR_REPO_NAME>/",
      "scripts": {
        "dev": "vite",
        "build": "vite build",
        "lint": "eslint . --ext js,jsx --report-unused-disable-directives --max-warnings 0",
        "preview": "vite preview",
        "predeploy": "npm run build",
        "deploy": "gh-pages -d dist"
      },
      // ... other dependencies
    }
Deploy to GitHub Pages.
Run the deploy script to build your application and push the dist folder to the gh-pages branch.
Code

    npm run deploy
Configure GitHub Pages in Repository Settings.
Go to your GitHub repository settings, navigate to the "Pages" section, and ensure "Deploy from a branch" is selected as the source, with "gh-pages" as the branch. Save the changes.
Your Vite React application will now be accessible at the URL specified in your homepage property in package.json.