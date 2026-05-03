# Football-Themed Portfolio

Your personal portfolio with a football/coaching theme featuring an interactive tactics board!

## Location
This project is located at: `C:\Users\okafo\Personal project\my-app`

## How to Run

### Option 1: Using Command Prompt (Recommended)
1. Open Command Prompt (cmd)
2. Navigate to your project:
   ```
   cd "C:\Users\okafo\Personal project\my-app"
   ```
3. Start the development server:
   ```
   npm start
   ```
4. Open your browser to `http://localhost:3000`

### Option 2: Using VS Code
1. Open VS Code
2. Open the folder: `C:\Users\okafo\Personal project\my-app`
3. Open the integrated terminal (Ctrl + `)
4. Run: `npm start`
5. Open your browser to `http://localhost:3000`

### Option 3: Using WSL
1. Open WSL terminal
2. Navigate to: `cd "/mnt/c/Users/okafo/Personal project/my-app"`
3. Run: `npm start`
4. Open your browser to `http://localhost:3000`

## Troubleshooting

### If npm start doesn't work:
1. Make sure Node.js is installed: `node --version`
2. Reinstall dependencies: `npm install`
3. Try again: `npm start`

### If port 3000 is already in use:
- The error will suggest another port (like 3001)
- Press 'Y' to use the suggested port

### If you see a blank page:
- Check the browser console for errors (F12)
- Make sure the server is running
- Try clearing browser cache and refresh

## Customization Guide

### 1. Update Your Personal Info

**Hero Section** (`src/components/Hero.js`):
- Line 17: Change "Your Name" to your name
- Line 18: Change "Full Stack Developer" to your title

**Footer** (`src/components/Footer.js`):
- Line 14: Update email address
- Lines 17-28: Update GitHub, LinkedIn, Twitter URLs

### 2. Update Your Skills

**Tactics Board** (`src/components/TacticsBoard.js`):
- Lines 7-20: Modify the `skills` array
- Change skill names, levels (Expert/Advanced/Intermediate/Beginner)
- Adjust positions if needed (x: 0-100, y: 0-100)

### 3. Add Your Real Projects

**Projects Section** (`src/components/Projects.js`):
- Lines 7-37: Replace placeholder projects
- For each project, update:
  - `title`: Project name
  - `description`: What the project does
  - `image`: Path to project screenshot (or leave null)
  - `techStack`: Array of technologies used
  - `liveUrl`: Link to live demo
  - `githubUrl`: Link to GitHub repo

### 4. Add Project Images

1. Save images in `public/images/` folder
2. Update project objects: `image: "/images/project1.png"`
3. Recommended image size: 600x400px

## Color Customization

To change colors, edit `src/App.css` (lines 1-14):
- `--pitch-green`: Main green color
- `--gold`: Accent color
- `--white`: Text and backgrounds

## Features

- Responsive design (works on mobile, tablet, desktop)
- Interactive tactics board with hover tooltips
- Animated hero section with football field background
- Project cards with hover effects
- Smooth scrolling between sections
- Football-themed stats display

## Build for Production

To create a production build:
```
npm run build
```

This creates a `build` folder with optimized files ready for deployment.

## Deploy Your Portfolio

Popular options:
- **Netlify**: Drag and drop the `build` folder
- **Vercel**: Connect your GitHub repo
- **GitHub Pages**: Use `gh-pages` package
- **Any web host**: Upload the `build` folder contents

Enjoy your portfolio!
