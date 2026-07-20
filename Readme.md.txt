					Laundry Services - Hamburger Menu (Mobile)
Aim:

To develop a responsive hamburger menu for the mobile view of a laundry services web app, using only CSS (no JavaScript), so that navigation links collapse into a menu icon on small screens and expand into a right-side panel when clicked.

Software Used:
Visual Studio Code (code editor)
Google Chrome (for testing responsive view)
HTML5
CSS3
Requirements:
Basic understanding of HTML structure 
Basic understanding of CSS selectors and properties
Concepts used: Flexbox, CSS Variables, Media Queries, Pseudo-classes, Positioning (absolute/relative)
Procedure:

Step 1: Build the base HTML structure Created the navbar (logo, nav links, username) and hero section (heading, paragraph, button, image) inside index.html, and linked the external stylesheet using <link rel="stylesheet" href="style.css">.

Step 2: Style the desktop layout Used display: flex on the navbar and hero section to align items in a row, with justify-content and align-items for spacing and alignment.

Step 3: Set up CSS variables Defined reusable values (colors, font sizes, image width) inside :root so they can be changed in one place and reused with var(--name) throughout the file.

Step 4: Make the layout responsive Added two @media breakpoints:

max-width: 1024px → reduces font sizes and image width for tablets
max-width: 480px → hides nav links, stacks the hero section vertically using flex-direction: column

Step 5: Add the hamburger icon Added a <button class="hamburger-btn"> containing the ☰ character (&#9776;), styled to remove default button appearance, and hidden by default using display: none. Made it visible only inside the 480px media query.

Step 6: Build the mobile menu panel Added a <div class="mobile-menu"> right after the hamburger button in the HTML, containing the nav links. Positioned it using position: absolute so it sits on the right side of the screen, and hid it by default with display: none.

Step 7: Connect the button to the menu using pure CSS Used the :focus pseudo-class with the sibling selector to show the menu only when the button is clicked/focused:

Step 8: Test across screen sizes Opened index.html in Chrome, used DevTools' device toolbar to check desktop, tablet, and mobile views, and confirmed the hamburger menu opens and closes correctly on click.

Conclusion
The task was completed by building a fully responsive layout that adapts across desktop, tablet, and mobile views using Flexbox, CSS variables, and media queries.