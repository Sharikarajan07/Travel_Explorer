# 🌍 Travel Explorer

> **A modern, responsive travel discovery web application designed to inspire your next adventure.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

Travel Explorer is an intuitive web application that helps users discover amazing destinations worldwide. Built with modern web technologies, it offers a seamless browsing experience across all devices while providing comprehensive travel information including destination details, weather updates, and curated travel recommendations.

## ✨ Features

- **Destination Discovery** - Browse curated travel destinations with high-quality imagery
- **Weather Integration** - Real-time weather information for travel planning  
- **Responsive Design** - Optimized experience across desktop, tablet, and mobile devices
- **Modern HTML5** - Semantic markup with accessibility standards
- **Tailwind CSS** - Utility-first styling with custom design system
- **Cross-Browser Compatible** - Supports all modern browsers

## 📋 Prerequisites

- **Node.js** v16.x or higher ([Download](https://nodejs.org/))
- **npm** v8.x or higher (included with Node.js)
- **Modern Browser** (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)

## 🚀 Quick Start

### **Installation & Setup**

1. **Clone the repository:**
```bash
git clone <repository-url>
cd travel_explorer
```

2. **Install dependencies:**
```bash
npm install
```

3. **Start development (Two-Terminal Setup):**

**Terminal 1 - CSS Watcher:**
```bash
npm run dev
```

**Terminal 2 - HTTP Server:**
```bash
npm start
```

Your browser will automatically open to `http://localhost:3000`.

### **Alternative: Single Command**
```bash
# Build CSS once, then start server
npm run build:css && npm start
```

## 📁 Project Structure

```
travel_explorer/
├── css/
│   ├── tailwind.css   # Tailwind source file
│   └── main.css       # Compiled CSS (generated)
├── pages/             # HTML pages
│   ├── home_discovery.html       # Main home page
│   ├── destinations_gallery.html # Destinations gallery
│   ├── weather_details.html      # Weather information
│   └── about_travel_hub.html     # About page
├── public/
│   └── manifest.json  # Web app manifest
├── index.html         # Main entry point (redirects to home)
├── package.json       # Project dependencies and scripts
├── tailwind.config.js # Tailwind CSS configuration
├── favicon.svg        # Modern favicon
└── favicon.ico        # Traditional favicon
```

## 🔧 Available Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start CSS watcher for development |
| `npm start` | Start HTTP server (opens localhost:3000) |
| `npm run build:css` | Build CSS for production |
| `npm run watch:css` | Watch CSS files for changes |
| `npm run serve` | Start production server |

## 🛠️ Troubleshooting

### **Port Already in Use Error (EADDRINUSE)**
If you get a port 3000 error, use a different port:

```bash
# Use different ports
npx http-server . -p 3001 -o
npx http-server . -p 3002 -o
npm start -- -p 8080

# Find what's using port 3000 (Windows)
netstat -ano | findstr :3000

# Kill process using port 3000
taskkill /PID <PID_NUMBER> /F
```

### **Other Common Issues**

| Issue | Solution |
|-------|----------|
| CSS not updating | `npx tailwindcss -i ./css/tailwind.css -o ./css/main.css --watch --poll` |
| Browserslist warning | `npx update-browserslist-db@latest` |
| Cache issues | Press `Ctrl + Shift + R` or use `npx http-server . -p 3000 -c-1` |

## 🧩 Customization

To customize the Tailwind configuration, edit the `tailwind.config.js` file:

```javascript
module.exports = {
  content: ["./**/*.{html,js}"],
  theme: {
    extend: {
      // Add custom colors, fonts, spacing, etc.
    },
  },
  plugins: [],
}
```

## 📦 Production Build

```bash
# Build optimized CSS
npm run build:css

# Serve production build
npm run serve
```

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Unsplash** - High-quality destination imagery
- **Tailwind CSS** - Utility-first CSS framework
- **Modern Web Standards** - HTML5, CSS3, and JavaScript ES6+

---

<div align="center">
  <p>Built with ❤️ for travel enthusiasts worldwide</p>
</div>