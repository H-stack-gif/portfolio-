# Portfolio Website

A beautiful, aesthetic, minimalist portfolio website with clean animations and modern design.

## Features

✨ **Clean & Minimalist Design** - Beautiful aesthetics with purposeful whitespace
🎨 **Smooth Animations** - Elegant transitions and interactive elements
📱 **Fully Responsive** - Works perfectly on all devices
🎯 **Easy Navigation** - Intuitive menu with quick access buttons
⚡ **Fast & Lightweight** - Optimized performance
🎭 **Custom Cursor** - Interactive cursor effects (desktop only)
📊 **Progress Tracking** - Visual scroll progress indicator

## Pages

- **Home** (`index.html`) - Hero section with "unlock the Unexpected" design
- **Me** (`me.html`) - About section with personal information and journey
- **Works** (`works.html`) - Portfolio projects showcase
- **Courses** (`courses.html`) - Educational background and certifications
- **Skills** (`skills.html`) - Technical and soft skills display

## Customization Guide

### 1. Personal Information

**Update the homepage** (`index.html`):
- Change the hero title and subtitle
- Update the description text
- Modify the year (Est. 2025)

**Update About Me page** (`me.html`):
- Replace `[Your Name]` with your actual name
- Customize your bio and journey sections
- Update contact email in the "Get In Touch" button

### 2. Projects (Works page)

Edit `works.html` to add your projects:
- Replace project titles and descriptions
- Change project categories/technologies
- Update gradient colors for each project card
- Add real project links when available

### 3. Courses

Modify `courses.html`:
- Add your actual certifications
- Update course names and institutions
- Adjust completion percentages for in-progress courses
- Add new courses or remove placeholder ones

### 4. Skills

Update `skills.html`:
- Add or remove skills based on your expertise
- Change skill icons (using emojis or icon libraries)
- Modify skill categories
- Update soft skills descriptions

### 5. Colors & Styling

Edit `style.css` to customize the color scheme:

```css
:root {
    --primary-color: #0a0a0a;      /* Main text color */
    --secondary-color: #6b6b6b;    /* Secondary text */
    --accent-color: #2b7de9;       /* Accent/highlight color */
    --bg-color: #fafafa;           /* Background color */
    --white: #ffffff;              /* White */
}
```

### 6. Fonts

The website uses:
- **Inter** - For body text and navigation
- **Playfair Display** - For large headings

To change fonts, update the Google Fonts import in `style.css`:
```css
@import url('https://fonts.googleapis.com/css2?family=YourFont:wght@300;400;500;600;700&display=swap');
```

## How to Use

1. **View Locally**
   - Simply open `index.html` in your web browser
   - All pages are linked and ready to navigate

2. **Deploy**
   - Upload all files to your web hosting service
   - Or use platforms like:
     - GitHub Pages
     - Netlify
     - Vercel
     - Cloudflare Pages

3. **Customize Content**
   - Replace placeholder text with your actual information
   - Add real project images and links
   - Update contact information

## File Structure

```
portfolio/
├── index.html          # Homepage
├── me.html            # About page
├── works.html         # Projects page
├── courses.html       # Courses page
├── skills.html        # Skills page
├── style.css          # All styles
├── script.js          # Interactive features
└── README.md          # This file
```

## Animation Features

- **Page Load Animations** - Smooth fade-in effects
- **Scroll Animations** - Elements animate as you scroll
- **Hover Effects** - Interactive card and button animations
- **Custom Cursor** - Follows mouse movement (desktop)
- **Progress Bar** - Shows scroll position
- **Mobile Menu** - Animated hamburger menu

## Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## Tips for Customization

1. **Keep it minimal** - The design works best with concise, purposeful content
2. **Use quality images** - If adding images, ensure they're optimized for web
3. **Maintain consistency** - Stick to the established color scheme and spacing
4. **Test responsiveness** - Check how changes look on different screen sizes
5. **Performance** - Keep animations smooth by avoiding heavy scripts

## Adding Your Own Content

### Adding a New Project Card

In `works.html`, copy this template:

```html
<div class="card">
    <div style="background: linear-gradient(135deg, #color1 0%, #color2 100%);
                height: 200px; margin: -2rem -2rem 1.5rem -2rem;
                border-radius: 12px 12px 0 0;"></div>
    <div class="card-title">Project Name</div>
    <div class="card-subtitle">Category • Type</div>
    <p class="card-description">Your project description here.</p>
    <div style="margin-top: 1.5rem; display: flex; gap: 0.5rem; flex-wrap: wrap;">
        <span style="background: #f0f0f0; padding: 0.4rem 0.8rem;
                     border-radius: 20px; font-size: 0.8rem;">Tech 1</span>
        <span style="background: #f0f0f0; padding: 0.4rem 0.8rem;
                     border-radius: 20px; font-size: 0.8rem;">Tech 2</span>
    </div>
</div>
```

### Adding a New Skill

In `skills.html`:

```html
<div class="skill-item">
    <div class="skill-icon">🎯</div>
    <div class="skill-name">Skill Name</div>
</div>
```

## License

Feel free to use this template for your personal portfolio!

## Support

If you need to make changes or have questions about customization, refer to the comments in the code or modify the HTML/CSS as needed.

---

**Made with care for aesthetic minimalism** ✨
