# Zack's Bagels Website - AI Agent Instructions

## Project Overview
This is a static restaurant website built with HTML and CSS. The site features a modern, responsive design with a fixed header navigation and sections for menu, about, and contact information.

## File Structure
- `index.html` - Main entry point containing site structure and content
- `styles.css` - Global styles and layout definitions
- `images/` - Directory containing site images and assets

## Key Components and Patterns

### Header Structure
The header uses a three-column layout pattern:
```html
<header>
  <nav>...</nav>        <!-- Left: Navigation links -->
  <div>...</div>        <!-- Center: Logo -->
  <div>...</div>        <!-- Right: Language/Icons -->
</header>
```

### Styling Conventions
- Use semantic HTML5 elements (`header`, `nav`, `main`, etc.)
- Apply CSS classes for styling rather than IDs
- Follow BEM naming convention for classes: `block__element--modifier`
- Maintain responsive design with mobile-first approach

### Navigation
- Fixed header that stays in place while scrolling
- Responsive navigation that adapts to different screen sizes
- Language selection in top right
- Shopping cart and account access icons

## Development Workflow
1. Make changes to HTML structure in `index.html`
2. Update corresponding styles in `styles.css`
3. Test responsiveness across different viewport sizes
4. Optimize images before adding to `images/` directory

## Common Operations
- Adding new sections: Use semantic HTML5 elements and follow existing BEM patterns
- Styling updates: Add new styles at the end of relevant sections in `styles.css`
- Image optimization: Compress images before adding to `images/` directory