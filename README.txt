================================================================================
                     MUMBLEVOIP WEBSITE - README
================================================================================

Welcome! This is a professional, modern, responsive multi-page website built 
with HTML, CSS, and JavaScript for MumbleVoIP - a professional voice 
communication platform.

================================================================================
                          FILE STRUCTURE
================================================================================

mumble2/
│
├── index.html          # Home page with hero section and features
├── about.html          # About page with mission, vision, and values
├── contact.html        # Contact page with Google Form integration
├── download.html       # Download page with platform options
├── style.css           # All styling and responsive design
├── script.js           # JavaScript for interactivity and animations
└── README.txt          # This file (setup and customization guide)

================================================================================
                      HOW TO RUN THE SITE LOCALLY
================================================================================

METHOD 1: Direct Opening (Simple)
----------------------------------
1. Navigate to the folder containing these files
2. Double-click on "index.html" to open it in your default browser
3. Navigate through the site using the menu

METHOD 2: Local Web Server (Recommended)
-----------------------------------------
Using Python (if installed):
  Python 3: python -m http.server 8000
  Python 2: python -m SimpleHTTPServer 8000
  Then open: http://localhost:8000

Using Node.js (if installed):
  npx http-server -p 8000
  Then open: http://localhost:8000

Using VS Code:
  Install "Live Server" extension
  Right-click on index.html → "Open with Live Server"

================================================================================
                        CUSTOMIZATION GUIDE
================================================================================

1. CHANGING COLORS
------------------
Open "style.css" and modify the color variables at the top:

:root {
    --primary-color: #4361EE;      /* Main brand color (blue) */
    --secondary-color: #FFFFFF;     /* White/background */
    --accent-color: #219EBC;        /* Accent color (cyan) */
    --text-primary: #2C3E50;        /* Main text color */
    --text-secondary: #5A6C7D;      /* Secondary text color */
}

Replace the hex values with your preferred colors.

2. CHANGING LINKS
-----------------
Official Site Link:
  - Find: href="https://mumble133.info/"
  - Replace with your official site URL in all HTML files

Google Form Link (Contact Page):
  - Open: contact.html
  - Find: href="https://docs.google.com/forms/d/e/1FAIpQLSc3FkGwxh3BZP1NpzP8ZtlP8HJAx1KkcXCSenweRkemauUgBQ/viewform?usp=header"
  - Replace with your Google Form URL

Download Page Link:
  - Open: download.html
  - Find: href="https://mumble133.info/download/"
  - Replace with your download page URL

GitHub Link:
  - Find: href="https://github.com/unlocker-pro/mumble133"
  - Replace with your GitHub repository URL in all HTML files

3. CHANGING TEXT CONTENT
-------------------------
Home Page (index.html):
  - Hero section: Edit <h1> and <p> tags in the "hero-content" section
  - Features: Modify content in "feature-card" divs
  - Use cases: Update "use-case-card" content

About Page (about.html):
  - Mission & Vision: Edit "mv-card" sections
  - Values: Modify "value-card" content
  - Story: Update the "about-intro" paragraphs

Contact Page (contact.html):
  - Instructions: Edit paragraphs in "contact-intro"
  - Button text: Modify the text inside the download button
  - Info cards: Update "info-card" content

Download Page (download.html):
  - Platform info: Edit "platform-card" sections
  - Features list: Modify "feature-item" content
  - Requirements: Update "requirement-card" details

4. CHANGING FONTS
-----------------
The site uses "Poppins" font from Google Fonts.

To change the font:
1. Visit https://fonts.google.com/
2. Select your preferred font
3. Copy the <link> tag provided
4. Replace the existing Google Fonts link in ALL HTML files
5. Update the font-family in style.css:
   
   body {
       font-family: 'YourFont', -apple-system, BlinkMacSystemFont, sans-serif;
   }

5. CHANGING KEYWORDS & SEO
--------------------------
Focus Keyword: "mumble voip"
  - Current link: https://mumble133.info/
  - Located in: index.html (features section)
  - To change: Update the anchor text and href attribute

Meta Tags:
  - Each HTML file has <meta name="description"> in the <head>
  - Update these for better SEO

Page Titles:
  - Change <title> tags in each HTML file for custom browser titles

6. FOOTER CUSTOMIZATION
-----------------------
Copyright Year:
  - The year is automatically updated by JavaScript (script.js)
  - Manual change: Find "&copy; 2024" in each HTML file

Credit Text:
  - Find: "Designed & Developed with ❤️ by Professional Web Solutions"
  - Replace with your name or brand

Social Links:
  - Add more social icons in the "social-links" div
  - Use SVG icons from https://icons.getbootstrap.com/

7. NAVIGATION MENU
------------------
To add/remove menu items:
  - Open any HTML file
  - Find the <ul class="nav-menu"> section
  - Add/remove <li> items following the existing pattern
  - Update all HTML files to maintain consistency

8. ADDING NEW PAGES
-------------------
1. Create a new HTML file (e.g., "services.html")
2. Copy the structure from any existing HTML file
3. Keep the same header and footer
4. Create custom content in the <main> section
5. Add the new page link to the navigation menu in ALL HTML files
6. Add the page link to the footer in ALL HTML files

================================================================================
                      RESPONSIVE DESIGN
================================================================================

The website is fully responsive and optimized for:
  - Desktop: 1920px and above
  - Laptop: 1024px - 1919px
  - Tablet: 768px - 1023px
  - Mobile: 320px - 767px

Breakpoints are defined in style.css:
  - @media (max-width: 968px)   /* Tablet */
  - @media (max-width: 768px)   /* Large mobile */
  - @media (max-width: 480px)   /* Small mobile */

================================================================================
                      BROWSER COMPATIBILITY
================================================================================

Tested and working on:
  ✓ Google Chrome (latest)
  ✓ Mozilla Firefox (latest)
  ✓ Microsoft Edge (latest)
  ✓ Safari (latest)
  ✓ Opera (latest)

Note: Internet Explorer is NOT supported (uses modern CSS features)

================================================================================
                      FEATURES INCLUDED
================================================================================

✓ Fully responsive design for all devices
✓ Modern gradient color scheme with professional aesthetics
✓ Smooth scroll animations and transitions
✓ Mobile-friendly hamburger menu
✓ Floating card animations on home page
✓ Hover effects on all interactive elements
✓ SEO-friendly semantic HTML structure
✓ Fast loading with optimized CSS
✓ Accessibility features (ARIA labels, keyboard navigation)
✓ Cross-browser compatible
✓ Clean, maintainable code structure

================================================================================
                      TECHNICAL DETAILS
================================================================================

HTML5 Features Used:
  - Semantic elements (header, nav, main, section, footer)
  - Meta tags for SEO and responsiveness
  - External links with rel="noopener" for security

CSS3 Features Used:
  - CSS Grid and Flexbox for layouts
  - CSS Variables for easy customization
  - Gradient backgrounds
  - Transform and transition animations
  - Media queries for responsiveness
  - Box shadows for depth

JavaScript Features:
  - Mobile menu toggle functionality
  - Smooth scroll for anchor links
  - Intersection Observer for fade-in animations
  - Dynamic year update in footer
  - Keyboard accessibility (ESC to close menu)
  - Active page highlighting in navigation

================================================================================
                      PERFORMANCE TIPS
================================================================================

1. Image Optimization:
   - If you add images, compress them using tools like TinyPNG
   - Use WebP format for better compression
   - Add lazy loading: <img loading="lazy" src="...">

2. Code Optimization:
   - Minify CSS and JS for production (use online minifiers)
   - Combine multiple CSS/JS files if you add more
   - Enable GZIP compression on your web server

3. Hosting Recommendations:
   - GitHub Pages (Free, easy deployment)
   - Netlify (Free, automatic deployments)
   - Vercel (Free, excellent performance)
   - Traditional hosting (Bluehost, HostGator, etc.)

================================================================================
                      DEPLOYMENT GUIDE
================================================================================

GITHUB PAGES:
1. Create a GitHub repository
2. Upload all files to the repository
3. Go to Settings → Pages
4. Select main branch as source
5. Your site will be live at: https://username.github.io/repo-name/

NETLIFY:
1. Create a Netlify account (free)
2. Drag and drop the project folder
3. Your site will be live instantly with a custom URL
4. Optional: Connect a custom domain

FTP UPLOAD:
1. Get hosting with cPanel or FTP access
2. Use FileZilla or any FTP client
3. Upload all files to public_html or www directory
4. Access via your domain name

================================================================================
                      TROUBLESHOOTING
================================================================================

Problem: Mobile menu not working
Solution: Ensure script.js is properly linked before </body> tag

Problem: Styles not loading
Solution: Check that style.css path is correct in all HTML files

Problem: Links not working
Solution: Verify all file names match exactly (case-sensitive on servers)

Problem: Forms not submitting
Solution: The contact form uses an external Google Form link (opens in new tab)

Problem: Page looks broken on mobile
Solution: Check that meta viewport tag exists in <head> of all HTML files

================================================================================
                      SUPPORT & CREDITS
================================================================================

Design Inspiration: mumble133.info
Color Palette: #4361EE, #FFFFFF, #219EBC
Font: Poppins (Google Fonts)
Icons: SVG from Bootstrap Icons
Framework: Pure HTML, CSS, JavaScript (No external dependencies)

For questions or issues:
- Check this README file thoroughly
- Validate your HTML at: https://validator.w3.org/
- Validate your CSS at: https://jigsaw.w3.org/css-validator/
- Test responsiveness at: https://responsivedesignchecker.com/

================================================================================
                      LICENSE & USAGE
================================================================================

This website template is created for MumbleVoIP project.
Feel free to customize and use it for your purposes.

IMPORTANT:
- Replace all placeholder links with your actual links
- Update content to match your brand/project
- Test thoroughly before deploying to production
- Keep backups of your customized version

================================================================================

                    Thank you for using this template!
                    Happy customizing and best of luck! 🚀

================================================================================
