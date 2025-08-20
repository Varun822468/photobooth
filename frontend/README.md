# JavaScript + Tailwind CSS Project

A modern frontend development setup with JavaScript and Tailwind CSS, featuring Vite for fast development and building.

## 🚀 Features

- **Vite** - Lightning-fast build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **Modern JavaScript** - ES modules and latest features
- **Hot Module Replacement** - Instant updates during development
- **Responsive Design** - Mobile-first approach
- **Interactive Demo** - Sample functionality to get started

## 📦 Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start development server:**
   ```bash
   npm run dev
   ```

3. **Open your browser:**
   The development server will automatically open at `http://localhost:3000`

## 🛠️ Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally
- `npm run watch:css` - Watch Tailwind CSS for changes

## 📁 Project Structure

```
project/
├── index.html              # Main HTML file
├── src/
│   ├── main.js            # Main JavaScript file
│   └── style.css          # Tailwind CSS and custom styles
├── package.json           # Dependencies and scripts
├── tailwind.config.js     # Tailwind CSS configuration
├── postcss.config.js      # PostCSS configuration
├── vite.config.js         # Vite configuration
└── README.md              # This file
```

## 🎨 Customization

### Adding Custom Styles

Edit `src/style.css` to add your own styles:

```css
@layer components {
  .my-custom-class {
    @apply bg-blue-500 text-white px-4 py-2 rounded;
  }
}
```

### Tailwind Configuration

Modify `tailwind.config.js` to customize colors, spacing, and other design tokens:

```javascript
export default {
  theme: {
    extend: {
      colors: {
        'custom-blue': '#1234567',
      }
    }
  }
}
```

## 🔧 Development

### Adding New JavaScript Modules

Create new files in the `src/` directory and import them in `main.js`:

```javascript
// src/utils.js
export function formatDate(date) {
  return new Intl.DateTimeFormat('en-US').format(date);
}

// src/main.js
import { formatDate } from './utils.js';
```

### Adding New Pages

Create new HTML files and link them from your main page, or use a router for single-page applications.

## 📱 Responsive Design

The project includes responsive design patterns using Tailwind's responsive prefixes:

- `sm:` - Small screens (640px+)
- `md:` - Medium screens (768px+)
- `lg:` - Large screens (1024px+)
- `xl:` - Extra large screens (1280px+)

## 🚀 Deployment

1. **Build for production:**
   ```bash
   npm run build
   ```

2. **Preview production build:**
   ```bash
   npm run preview
   ```

3. **Deploy the `dist/` folder** to your hosting service of choice.

## 📚 Resources

- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Vite Documentation](https://vitejs.dev/guide/)
- [JavaScript ES6+ Features](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

---

Happy coding! 🎉
