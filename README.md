# GenLab - AWS Resource Access Frontend

A Vue 3 + Vite frontend for AWS model selection and image generation.

## Features

- **Model Selection**: Dropdown to choose from available AWS models
- **Prompt Input**: Text area for detailed prompt input
- **Image Display**: Display area for generated images
- **Status Bar**: Real-time operation feedback

## Project Setup

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

```bash
npm install
```

### Development

Run the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### Build

Build for production:

```bash
npm run build
```

### Preview

Preview the production build:

```bash
npm run preview
```

## Project Structure

```
src/
  ├── main.js          # Application entry point
  └── App.vue          # Main application component
index.html             # HTML template
vite.config.js         # Vite configuration
package.json           # Project dependencies and scripts
```

## AWS Integration

Currently, the image generation uses a placeholder API. To integrate with AWS services:

1. Update the `generateImage()` method in `App.vue` with your AWS API endpoint
2. Add AWS SDK dependencies to `package.json`
3. Configure AWS credentials and region

## License

MIT
