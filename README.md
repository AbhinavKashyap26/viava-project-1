# React Router App

A modern single-page application (SPA) built with React, Vite, and React Router. This project demonstrates seamless client-side navigation between multiple pages without page reloads.

## Features

- ⚡ **Fast Development** - Built with Vite for lightning-fast HMR (Hot Module Replacement)
- 🚀 **React 18** - Latest React version with concurrent rendering
- 🧭 **React Router v6** - Modern routing with nested routes support
- 📱 **Responsive Design** - Mobile-friendly UI
- 🎨 **Clean Styling** - Modern CSS with smooth transitions

## Pages

1. **Home** - Welcome page with introduction
2. **About** - Information about the app and its features
3. **Contact** - Contact form to get in touch

## Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd viva-react-app
```

2. Install dependencies:
```bash
npm install
```

## Development

Start the development server:
```bash
npm run dev
```

The app will open automatically at `http://localhost:3000`

## Build

Build for production:
```bash
npm run build
```

## Preview

Preview the production build locally:
```bash
npm run preview
```

## Technologies Used

- **React** - JavaScript library for building user interfaces
- **React Router DOM** - Client-side routing library
- **Vite** - Modern frontend build tool
- **JavaScript (ES6+)** - Latest JavaScript features

## Project Structure

```
src/
├── App.jsx              # Main application component with router setup
├── index.css            # Global styles
├── main.jsx             # Application entry point
└── pages/
    ├── Home.jsx         # Home page
    ├── About.jsx        # About page
    └── Contact.jsx      # Contact page
```

## How Navigation Works

Navigation between pages uses React Router's client-side routing:
- No full page reloads occur
- URL updates without HTTP requests
- State and component tree are preserved during navigation
- Smooth and instant transitions

## License

This project is open source and available for educational purposes.
