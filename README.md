# Lab 3: Responsive Personal Portfolio Website (Deepika.dev)

## Description
This project enhances the Lab 2 personal portfolio website using modern CSS3 features, including **Flexbox**, **CSS Grid**, **relative units (`rem`, `%`, `vh`)**, **CSS keyframe animations**, **interactive hover transitions**, and **responsive media queries**. The portfolio showcases my journey as a 1st-semester B.Tech CSE (AI & ML) student and classical vocal artist across six structured pages (`Home`, `About`, `Skills`, `Projects`, `Achievements`, and `Contact`).

## Key Enhancements Made
- **Modern Layouts:** Used Flexbox for navigation headers, hero alignment, and sidebars, and CSS Grid for overview cards, projects, skills, and contact sections.
- **Animations & Hover Effects:** Added a continuous color-shifting `@keyframes` animation on the hero title ("a Vocal Artist."), page fade-in transitions, and smooth hover elevation on cards and buttons.
- **Scalable Units:** Built with `rem`, `%`, and `vh` units for consistent typography and spacing across devices.

## Steps to View Responsive Behavior (Breakpoints Tested)
1. Open `index.html` in Google Chrome or any modern web browser.
2. Right-click anywhere on the page and select **Inspect** (or press `Ctrl + Shift + I` / `F12`).
3. Click the **Toggle Device Toolbar** icon (`Ctrl + Shift + M`) to test responsive screen sizes:
   - **Desktop (`> 992px`):** Multi-column grids (3 columns on Home, 2 columns on Projects/Skills) and sticky sidebars display side-by-side.
   - **Tablet (`max-width: 992px`):** Grids collapse cleanly into a single column, and the right sidebar reflows neatly.
   - **Mobile (`max-width: 600px`):** The navigation bar stacks vertically, and the Hero section places the text content above the profile image.
