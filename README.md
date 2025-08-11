# Academic CV Website

A modern, responsive static website for academic professionals, inspired by the Hugo Blox Academic CV theme.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with smooth animations
- **Sections Include**:
  - Hero/Landing section with profile image
  - About section with education and research interests
  - Experience timeline
  - Publications list
  - Featured projects showcase
  - Contact form and information
- **Interactive Elements**: Smooth scrolling, mobile navigation, form handling
- **SEO Friendly**: Semantic HTML structure
- **Fast Loading**: Optimized CSS and JavaScript

## Getting Started

1. **Customize Content**: Edit `index.html` to replace placeholder content with your information:
   - Replace `<Your Name>` with your actual name
   - Update the hero section with your title and description
   - Add your education, experience, and research interests
   - Update publications and projects
   - Add your contact information

2. **Add Images**: 
   - Add your profile photo as `assets/images/profile.jpg`
   - Add project images as `assets/images/project1.jpg`, `project2.jpg`, etc.
   - Recommended profile image size: 300x300px (square, will be displayed as circle)

3. **Customize Styling**: 
   - Edit `assets/css/style.css` to modify colors, fonts, or layout
   - The main brand color is `#2563eb` (blue) - search and replace to change

4. **Update Links**:
   - Replace social media links in the hero section
   - Update publication DOI links and PDF links
   - Add your actual GitHub, Google Scholar, LinkedIn profiles

## File Structure

```
├── index.html              # Main HTML file
├── assets/
│   ├── css/
│   │   └── style.css      # Main stylesheet
│   ├── js/
│   │   └── script.js      # JavaScript functionality
│   └── images/            # Image assets
│       ├── profile.jpg    # Your profile photo
│       ├── project1.jpg   # Project images
│       ├── project2.jpg
│       └── project3.jpg
├── README.md              # This file
└── .git/                  # Git repository
```

## Customization Guide

### Colors
The main color scheme uses:
- Primary: `#2563eb` (blue)
- Text: `#1e293b` (dark gray)
- Secondary text: `#475569` (medium gray)
- Light text: `#64748b` (light gray)
- Background: `#f8fafc` (very light gray)

### Fonts
Uses Inter font from Google Fonts. To change:
1. Update the Google Fonts link in `index.html`
2. Update `font-family: 'Inter', sans-serif;` in `style.css`

### Sections
To add/remove sections:
1. Add/remove the section HTML in `index.html`
2. Add/remove corresponding navigation links
3. Update the JavaScript scroll detection if needed

## Contact Form

The contact form currently shows an alert on submission. To make it functional:

1. **Using Formspree** (recommended for static sites):
   - Sign up at [formspree.io](https://formspree.io)
   - Replace the form action with your Formspree endpoint
   - Uncomment the fetch code in `script.js`

2. **Using Netlify Forms**:
   - Add `netlify` attribute to the form tag
   - Deploy to Netlify

3. **Custom Backend**:
   - Set up your own server endpoint
   - Update the fetch URL in `script.js`

## Deployment

### GitHub Pages
1. Push to GitHub repository
2. Go to Settings > Pages
3. Select source branch (usually `main`)
4. Your site will be available at `https://yourusername.github.io/repository-name`

### Netlify
1. Connect your GitHub repository to Netlify
2. Deploy automatically on push

### Vercel
1. Import your GitHub repository to Vercel
2. Deploy with zero configuration

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## License

This template is free to use for personal and commercial projects.

## Credits

- Inspired by Hugo Blox Academic CV theme
- Icons from Font Awesome
- Fonts from Google Fonts
- Built with vanilla HTML, CSS, and JavaScript
