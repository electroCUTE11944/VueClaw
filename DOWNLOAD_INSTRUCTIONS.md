# Demo Vue App - Download Instructions

This is a simple Vue 3 demo application created by Bottock.

## What's Inside

- Vue 3 with Composition API
- Vite for fast development
- Basic component structure
- Ready to run and customize

## How to Run on Your Local Machine

### Prerequisites
You need to have Node.js installed on your machine.
- Download from: https://nodejs.org/ (LTS version recommended)

### Steps

1. **Extract the project folder** to your desired location

2. **Open a terminal/command prompt** and navigate to the project folder:
   ```bash
   cd demo-vue-app
   ```

3. **Install dependencies** (already done on the server, but you may need to run this on your machine):
   ```bash
   npm install
   ```

4. **Start the development server**:
   ```bash
   npm run dev
   ```

5. **Open your browser** and go to the URL shown in the terminal (usually `http://localhost:5173`)

## Available Commands

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## Project Structure

```
demo-vue-app/
├── src/
│   ├── App.vue          # Main application component
│   ├── main.js          # Application entry point
│   ├── assets/          # Static assets (images, styles)
│   └── components/      # Vue components
├── public/              # Public static files
├── index.html           # HTML entry point
├── package.json         # Project dependencies
└── vite.config.js       # Vite configuration
```

## Customization

- Edit `src/App.vue` to modify the main application
- Add new components in `src/components/`
- Modify styling in component `<style>` sections or `src/assets/`

## Need Help?

If you encounter any issues, please let Bottock know!

---

Created by: Bottock
Date: 2026-02-11
