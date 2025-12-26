# GenLab - AWS Resource Access Frontend

Vue 3 + Vite frontend for AWS model selection and image generation.

## Features
- Model selection dropdown
- Prompt input interface
- Image display area
- Status bar for operation feedback

## Setup Progress

- [x] Created .github directory and copilot-instructions.md
- [x] Scaffold Vite Vue 3 project
- [x] Customize components for AWS app
- [x] Install required extensions
- [x] Verify project compiles
- [x] Create dev server task
- [x] Update documentation

## Getting Started

Run the dev server:
```bash
npm run dev
```

Build for production:
```bash
npm run build
```

## Project Structure

- `src/App.vue` - Main component with model selection, prompt input, and image display
- `src/main.js` - Application entry point
- `vite.config.js` - Vite configuration
- `package.json` - Dependencies and scripts

## Next Steps

- Connect to AWS services (update API endpoint in App.vue)
- Add AWS SDK dependencies
- Configure authentication and region settings
