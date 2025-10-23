# Fauve Coffee Berlin - Website

A professional, responsive website for Fauve Coffee Berlin, a specialty coffee shop located in the heart of Berlin Mitte.

## About Fauve Coffee

Fauve Coffee is a quiet spot for specialty coffee and signature pastries, nestled inside the Lacoste Concept Store at Neue Schönhauser Str. 8, 10178 Berlin. Known for their exceptional flat whites, franzbrötchen, and focus on quality and sustainability.

**Hours:** Monday - Saturday: 11:00 - 18:30 | Sunday: Closed

## Design Inspiration

The website design is inspired by Fauve Coffee's actual aesthetic:
- **Primary Color**: Emerald Green (#00684A) - from the Lacoste branding
- **Style**: Modern, elegant, minimalist with French sophistication
- **Atmosphere**: Bright, airy, clean with large windows and white brick walls
- **Branding**: "Le Cafe Lacoste" sophistication meets Berlin specialty coffee culture

## Features

- **Responsive Design**: Fully responsive from 320px mobile to 4K displays
- **Modern UI/UX**: Clean, elegant interface with smooth animations
- **SEO Optimized**: Semantic HTML5 with proper meta tags
- **Accessibility**: WCAG 2.1 AA compliant
- **Performance**: Fast loading with optimized images
- **Interactive Elements**:
  - Smooth scroll navigation
  - Mobile-friendly hamburger menu
  - Interactive gallery with lightbox
  - Google Maps integration
  - Contact form
  - Social media links

## Technology Stack

- **HTML5**: Semantic markup
- **CSS3**: Modern Grid & Flexbox layouts
- **Vanilla JavaScript**: No dependencies, pure JS
- **Google Maps API**: Location integration
- **Google Fonts**: Playfair Display & Lato

## Local Setup

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Optional: Local web server (for best experience)

### Quick Start

1. **Clone the repository**:
   ```bash
   git clone https://github.com/f246632/fauve_coffee_berlin.git
   cd fauve_coffee_berlin
   ```

2. **Open directly in browser**:
   - Simply open `index.html` in your web browser
   - Or double-click the `index.html` file

3. **Using a local server** (recommended):

   **Option A - Python**:
   ```bash
   # Python 3
   python -m http.server 8000

   # Python 2
   python -m SimpleHTTPServer 8000
   ```
   Then visit: `http://localhost:8000`

   **Option B - Node.js (http-server)**:
   ```bash
   npx http-server -p 8000
   ```
   Then visit: `http://localhost:8000`

   **Option C - PHP**:
   ```bash
   php -S localhost:8000
   ```
   Then visit: `http://localhost:8000`

   **Option D - VS Code Live Server**:
   - Install "Live Server" extension
   - Right-click `index.html`
   - Select "Open with Live Server"

## Google Maps API Setup

To enable the interactive Google Maps feature:

1. Get a Google Maps API key from [Google Cloud Console](https://console.cloud.google.com/)
2. Enable the "Maps JavaScript API"
3. Replace `YOUR_API_KEY` in `index.html` (line 313) with your actual API key:
   ```html
   <script async defer src="https://maps.googleapis.com/maps/api/js?key=YOUR_ACTUAL_API_KEY&callback=initMap"></script>
   ```

Note: The map will show an error without a valid API key, but the rest of the site will function normally.

## Project Structure

```
fauve_coffee_berlin/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styles (responsive, animations)
├── js/
│   └── script.js       # Interactive functionality
├── images/             # Cafe photos
│   ├── coffee_1.jpg
│   ├── coffee_2.jpg
│   ├── coffee_3.jpg
│   ├── coffee_4.jpg
│   ├── coffee_5.jpg
│   ├── coffee_6.jpg
│   └── coffee_7.jpg
└── README.md          # This file
```

## Website Sections

1. **Hero** - Eye-catching landing section with call-to-action
2. **About** - Cafe story and unique features
3. **Menu** - Coffee, specialty drinks, and pastries with prices
4. **Gallery** - Photo gallery with lightbox viewer
5. **Location** - Address, hours, and interactive Google Map
6. **Contact** - Contact form for inquiries
7. **Footer** - Quick links and social media

## Customization

### Colors

Edit CSS variables in `css/styles.css`:
```css
:root {
    --primary-green: #00684A;
    --secondary-green: #2d7a5f;
    --accent-green: #8FBC8F;
    /* ... more colors */
}
```

### Content

- Edit text directly in `index.html`
- Replace images in the `images/` folder
- Update menu items and prices in the Menu section

### Fonts

The site uses Google Fonts:
- **Playfair Display** - Headings
- **Lato** - Body text

Change fonts by editing the Google Fonts link in `index.html` and updating the CSS variables.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Optimized images (under 250KB each)
- Minimal JavaScript (no frameworks)
- CSS Grid & Flexbox for layout
- Lazy loading for images
- Debounced scroll events

## Accessibility

- Semantic HTML5 elements
- ARIA labels where needed
- Keyboard navigation support
- Color contrast compliance
- Alt text for all images
- Focus states for interactive elements

## Future Enhancements

Potential features for future versions:
- Online ordering integration
- Blog section for coffee stories
- Newsletter signup
- Multilingual support (English/German)
- Instagram feed integration
- Online reservation system

## Contact Information

**Fauve Coffee Berlin**
- Address: Neue Schönhauser Str. 8, 10178 Berlin
- Location: Inside Lacoste Concept Store Berlin Mitte
- Hours: Mon-Sat 11:00-18:30, Sun Closed
- Instagram: [@fauvecoffee](https://www.instagram.com/fauvecoffee/)

## License

This project is created for Fauve Coffee Berlin. All rights reserved.

## Credits

- **Design & Development**: Custom responsive website
- **Photography**: Original cafe photos
- **Fonts**: Google Fonts (Playfair Display, Lato)
- **Maps**: Google Maps API
- **Icons**: Custom SVG icons

---

**Live Site**: [View on GitHub Pages](https://f246632.github.io/fauve_coffee_berlin/)

**Repository**: [github.com/f246632/fauve_coffee_berlin](https://github.com/f246632/fauve_coffee_berlin)

Built with ❤️ for Berlin's specialty coffee community
