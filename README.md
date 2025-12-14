# Personal Portfolio Website

A modern, responsive personal portfolio website to showcase your experience, skills, and professional background.

## Features

- **Modern Design**: Clean, professional design with smooth animations
- **Responsive Layout**: Works perfectly on desktop, tablet, and mobile devices
- **Easy to Customize**: Simple HTML structure that's easy to modify
- **Smooth Scrolling**: Enhanced navigation with smooth scroll effects
- **Interactive Elements**: Hover effects and animations throughout

## Getting Started

1. **Customize Your Information**:
   - Open `index.html` and replace all placeholder text with your actual information
   - Update "Your Name" throughout the file
   - Add your professional title/role
   - Fill in your experience, skills, and contact information

2. **Update Contact Links**:
   - Replace email address in the contact section
   - Update LinkedIn and GitHub URLs
   - Add or remove contact methods as needed

3. **Add Your Experience**:
   - Copy the timeline item structure for each job/position
   - Update job titles, company names, dates, and descriptions
   - Add bullet points for key achievements

4. **Customize Skills**:
   - Update skill categories to match your expertise
   - Add or remove skill tags as needed
   - Organize skills into relevant categories

5. **Personalize Colors** (Optional):
   - Open `styles.css`
   - Modify the CSS variables in the `:root` section to change colors
   - Primary color, text colors, and backgrounds can all be customized

## File Structure

```
webpage Lawski/
├── index.html      # Main HTML file
├── styles.css      # All styling
├── script.js       # JavaScript for interactivity
└── README.md       # This file
```

## Customization Tips

### Changing Colors
Edit the CSS variables at the top of `styles.css`:
```css
:root {
    --primary-color: #2563eb;    /* Main brand color */
    --secondary-color: #1e40af;  /* Secondary color */
    --text-primary: #1f2937;      /* Main text color */
    /* ... etc */
}
```

### Adding Sections
1. Add a new section in `index.html`
2. Add corresponding styles in `styles.css`
3. Add navigation link in the navbar

### Adding Resume PDFs
You can add downloadable resume links:
```html
<a href="resume.pdf" download class="btn btn-primary">Download Resume</a>
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Deployment

You can deploy this website to:
- **GitHub Pages**: Free hosting for static sites
- **Netlify**: Drag and drop deployment
- **Vercel**: Fast deployment with custom domains
- **Any web hosting service**: Just upload the files

## License

This is a personal portfolio template. Feel free to use and modify as needed.

