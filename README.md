# Arlo Support Simulator

A conversational AI support simulator for Arlo devices built with React and Tailwind CSS.

## Deployment to Netlify

### Option 1: Drag and Drop (Easiest)
1. Go to [Netlify Drop](https://app.netlify.com/drop)
2. Drag and drop the `index.html` file
3. Your site will be live instantly!

### Option 2: Git Deployment
1. Initialize a git repository:
   ```bash
   git init
   git add index.html netlify.toml README.md
   git commit -m "Initial commit"
   ```

2. Push to GitHub/GitLab/Bitbucket

3. In Netlify:
   - Click "New site from Git"
   - Connect your repository
   - Build settings:
     - Build command: (leave empty)
     - Publish directory: `.` (or leave empty)
   - Click "Deploy site"

### Option 3: Netlify CLI
1. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```

2. Deploy:
   ```bash
   netlify deploy --prod
   ```

## Files
- `index.html` - Main application file (contains everything)
- `netlify.toml` - Netlify configuration
- `README.md` - This file

## Features
- Conversational AI chat interface
- Device and issue selection bubbles
- Live agent transfer capability
- Phone call integration
- Support article browsing
- Responsive mobile-first design

## Notes
- All dependencies are loaded via CDN (React, Tailwind CSS, Babel)
- No build process required
- Works as a single-page application
