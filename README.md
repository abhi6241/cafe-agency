# Maison du Café - Premium Cafe Website Template

A stunning, high-end brochure website template for premium cafes and coffee shops. Built with 100% vanilla HTML, CSS, and JavaScript—no frameworks, no dependencies, just pure performance and beauty.

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## Deployment link

https://cafe-agency.vercel.app/

## ✨ Features

- **Cinematic Hero Section** - Full-height parallax background with elegant typography
- **Asymmetrical Story Layout** - Modern, magazine-style content presentation
- **Elegant Menu Grid** - CSS Grid layout with dotted price connectors
- **Masonry Gallery** - Dynamic photo grid with smooth hover zoom effects
- **Responsive Design** - Perfect on all devices (mobile-first approach)
- **Smooth Scroll Animations** - Intersection Observer API for reveal effects
- **Premium Typography** - Cormorant Garamond (serif) + Inter (sans-serif)
- **Zero Dependencies** - No React, no Tailwind, no Bootstrap—just pure web standards

## 🎨 Design Philosophy

This template embodies the aesthetic of a luxury coffee house:

- **Color Palette**: Deep espresso, warm beige, soft cream, subtle gold
- **Typography**: Sophisticated serif headings paired with clean sans-serif body text
- **Animations**: Subtle, elegant scroll reveals that enhance (not distract from) content
- **Performance**: Optimized for 100/100 PageSpeed scores

## 🚀 Quick Start

1. **Clone the repository**

   ```bash
   git clone https://github.com/yourusername/cafe-template.git
   cd cafe-template
   ```

2. **Open in browser**

   ```bash
   # Simply open index.html in your browser
   open index.html
   ```

3. **Customize content**
   - Edit `index.html` to update cafe name, menu items, and contact info
   - Modify `style.css` to adjust colors, fonts, and spacing
   - Replace placeholder images with your own photography

## 📁 Project Structure

```
cafeweb/
├── index.html          # Main HTML structure
├── style.css           # All styles (mobile-first, vanilla CSS)
├── README.md           # This file
└── .gitignore          # Git ignore rules
```

## 🎯 Customization Guide

### Changing Colors

Edit the CSS variables in `style.css`:

```css
:root {
  --color-espresso: #2c1810;
  --color-warm-brown: #5d4037;
  --color-soft-cream: #f5f0e8;
  --color-warm-beige: #e8dcc8;
  --color-gold: #c9a86a;
}
```

### Updating Menu Items

Edit the menu sections in `index.html`:

```html
<div class="menu__item">
  <span class="menu__item-name">Your Item Name</span>
  <span class="menu__item-dots"></span>
  <span class="menu__item-price">₹XXX</span>
</div>
```

### Adding Your Photos

Replace the Unsplash placeholder URLs in `style.css`:

```css
.hero {
  background-image: url("your-hero-image.jpg");
}

.gallery__item:nth-child(1) .gallery__image {
  background-image: url("your-gallery-image-1.jpg");
}
```

### Updating Contact Information

Edit the "Visit Us" section in `index.html`:

```html
<div class="visit__detail">
  <h3 class="visit__detail-title">Contact</h3>
  <p>Phone: <a href="tel:+919876543210">Your Phone</a></p>
  <p>Email: <a href="mailto:your@email.com">your@email.com</a></p>
</div>
```

### Updating Google Maps

Replace the iframe `src` with your location's embed URL:

1. Go to [Google Maps](https://www.google.com/maps)
2. Search for your location
3. Click "Share" → "Embed a map"
4. Copy the iframe code and replace in `index.html`

## 📱 Responsive Breakpoints

- **Mobile**: 320px - 767px (base styles)
- **Tablet**: 768px - 1023px
- **Desktop**: 1024px and above

## 🎭 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## ⚡ Performance

This template is built for speed:

- ✅ No JavaScript frameworks (vanilla JS only)
- ✅ No CSS frameworks (hand-crafted CSS)
- ✅ Minimal DOM manipulation
- ✅ Optimized animations (GPU-accelerated transforms)
- ✅ Intersection Observer for efficient scroll detection
- ✅ Semantic HTML for SEO

## 📄 License

MIT License - feel free to use this template for personal or commercial projects.

## 🙏 Credits

- Fonts: [Google Fonts](https://fonts.google.com/) (Cormorant Garamond & Inter)
- Placeholder Images: [Unsplash](https://unsplash.com/)

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📧 Contact

For questions or support, please open an issue on GitHub.

---

**Built with ❤️ and ☕ by your web agency in India**

_Crafting ultra-fast, beautiful websites for the hospitality industry_
