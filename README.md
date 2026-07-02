# E-Commerce Capstone Project

A full-stack, production-ready e-commerce product catalog application with modular frontend architecture, optimized asset delivery, and live deployment.

## 🎯 Features

- ✅ **Modular Frontend Architecture** - Organized component structure with separation of concerns
- ✅ **Client-Side Routing** - Seamless multi-page navigation with React Router
- ✅ **Asset Optimization** - Image compression, code splitting, lazy loading
- ✅ **Production Deployment** - Live on Vercel/Netlify with CI/CD
- ✅ **State Management** - Zustand for efficient global state
- ✅ **API Integration** - Axios with interceptors for backend communication
- ✅ **Performance Metrics** - Built-in bundle analysis and optimization

## 📁 Project Structure

```
ecommerce-capstone/
├── src/
│   ├── components/          # Reusable UI components
│   ├── pages/               # Page components
│   ├── store/               # Zustand state management
│   ├── hooks/               # Custom React hooks
│   ├── services/            # API services
│   ├── utils/               # Helper functions
│   ├── styles/              # Global styles
│   ├── App.jsx              # Main app component
│   └── main.jsx             # Entry point
├── public/                  # Static assets
├── vite.config.js           # Vite configuration
├── vercel.json              # Vercel deployment config
└── package.json             # Dependencies
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

```bash
# Clone repository
git clone https://github.com/aabi263/ecommerce-capstone.git
cd ecommerce-capstone

# Install dependencies
npm install

# Create environment file
cp .env.example .env.local
```

### Development

```bash
# Start development server
npm run dev

# Run linting
npm run lint

# Format code
npm run format
```

### Production Build

```bash
# Build for production
npm run build

# Preview production build
npm run preview

# Analyze bundle size
npm run analyze
```

## 🌐 Deployment

### Vercel (Recommended)

1. Push code to GitHub
2. Visit https://vercel.com/new
3. Import repository
4. Vercel auto-detects Vite configuration
5. Deploy!

### Netlify

1. Connect GitHub repository
2. Build command: `npm run build`
3. Publish directory: `dist`
4. Deploy!

## 📊 Performance Optimizations

- **Code Splitting** - Automatic chunk splitting for vendors, router, and API
- **Minification** - Terser compression with dead code elimination
- **Tree Shaking** - Unused code removal during build
- **Image Optimization** - Lazy loading and responsive images
- **Bundle Analysis** - Visualizer plugin to identify large packages

## 🔧 Configuration Files

- `vite.config.js` - Build tool configuration
- `vercel.json` - Vercel deployment settings
- `package.json` - Dependencies and scripts

## 📝 License

MIT
