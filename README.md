# sriharithamanikandan-portfolio
Sri Haritha Manikandan | Portfolio

An animated, single-page developer portfolio for Sri Haritha Manikandan, a third-year Computer Science and Engineering student at Muthayammal Engineering College, seeking Software Engineer and Web Development internships.

Built with plain HTML, CSS and JavaScript. No build step, no framework. Everything lives in one index.html.

Features
Terminal-style boot screen with a wipe reveal
Hero with a 3D particle globe (Three.js), glowing portrait card and floating tech chips
Dark and light themes with a one-click switch in the navbar
Animated flowing-wave background and a mouse-follow spotlight
Skills as flip cards with logos and category filters
Four project cards, each with its own animation (fraud detection, K-Means clusters, budget bars, to-do checklist) and a details modal
Internship cards with themed animations and a MERN flow diagram
DNA double-helix education timeline
Certifications section with a twinkling star background
Robot assistant that answers questions about the portfolio, speaks replies with a browser voice, and flies to different sections
One-click resume download
Click-to-copy phone number and email
Responsive layout and prefers-reduced-motion support
Sections

Home, About, Education, Skills, Projects, Experience (internships and certifications), Contact.

Tech Stack
Area	Tools
Markup and styling	HTML5, CSS3 (glassmorphism, keyframe animations)
Logic	Vanilla JavaScript
3D	Three.js (loaded from a CDN)
Animations	Canvas 2D, SVG, CSS
Voice	Web Speech API
Fonts	Space Grotesk and Inter (Google Fonts)
Run Locally
Clone the repository:
bash
git clone https://github.com/sriharithamanikandan/<repo-name>.git
cd <repo-name>
Open index.html in your browser, or serve it locally:
bash
python -m http.server 5500

Then visit http://localhost:5500.

An internet connection is needed for the Three.js library and Google Fonts. The 3D globe needs a browser with WebGL.

Deploy

The site is a static page, so it works on any static host.

GitHub Pages: Settings, Pages, Deploy from a branch, main, / (root)
Netlify: drag and drop the folder at app.netlify.com/drop, or connect this repository
Notes
The assistant is keyword-based and answers only from the details on this portfolio. It is not connected to an AI model.
The voice used by the assistant depends on the voices installed on the visitor's device and browser.
Contact
LinkedIn: https://www.linkedin.com/in/sri-haritha-m-913086391/
GitHub: https://github.com/sriharithamanikandan

© Sri Haritha Manikandan
