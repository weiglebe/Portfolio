# Benjamin Weigle | Portfolio

A personal portfolio website built as a school project at Michigan State University. It introduces who I am, showcases three of my projects with individual case study pages, and shares how to contact me.

**Live site:** [mi349portfolioweigle.netlify.app](https://mi349portfolioweigle.netlify.app/)

---

## About This Project

I'm an Information Science student interested in IT, cybersecurity and software development. This site is a place to bring my coursework together in one spot. I built it with plain HTML, CSS and JavaScript so I could focus on the fundamentals of web development: semantic structure, accessibility, and clean, readable code.

## Features

- **Single-page layout** with Home, About, Projects and Contact sections and in-page navigation
- **Project cards** with a summary, tools used, key highlights, and links to a full case study and source code
- **Case study pages** for each project (in the `projects/` folder)
- **Light and dark mode** toggle
- **Scroll animations** using the ScrollReveal library
- **Responsive design** that adapts to phone, tablet and desktop screens
- **Accessibility-focused markup**, including a skip link, labeled navigation, alt text, and a clear heading hierarchy

## Projects Featured

| Project | Focus | Tools |
| --- | --- | --- |
| Static Company Website on AWS | Cloud infrastructure | AWS EC2, Windows Server, IIS, S3, IAM, HTTPS |
| Unity Solar System Model | Interactive development | Unity, Itch.io |
| Choose Your Own Adventure | Python programming | Python, Turtle graphics |

Each project has its own case study page that explains the goals, process and results.

## Accessibility

Accessibility was a priority throughout the build. I ran the published site through Google PageSpeed Insights (Lighthouse) on November 5, 2026, and it scored **100/100** in Accessibility, Performance, Best Practices and SEO.

Built-in accessibility features include:

- A "Skip to main content" link that appears on keyboard focus
- Semantic elements (`header`, `nav`, `main`, `section`, `article`, `footer`)
- A logical heading structure and a labeled navigation region
- Descriptive alt text for images

Because an automated score does not cover everything, I also reviewed the site by hand. The full write-up is in [ACCESSIBILITY.md](ACCESSIBILITY.md).

## Built With

- HTML5
- CSS3 (`style.css` and `final.css`)
- JavaScript (`site.js`)
- [ScrollReveal](https://scrollrevealjs.org/) for scroll animations
- Netlify for hosting

## Project Structure

```
Portfolio/
├── index.html           # Main page
├── style.css            # Base styles
├── final.css            # Final styling and refinements
├── site.js              # Theme toggle and page interactions
├── content.md           # Written content for the site
├── ACCESSIBILITY.md     # Accessibility audit and notes
├── images/              # Photos, diagrams and favicon
├── projects/            # Individual case study pages
└── portfolio-js-lab/    # JavaScript lab work
```

## What I Learned

- Structuring a page with semantic HTML so it works well for both people and search engines
- Designing responsive layouts and a consistent light/dark theme with CSS
- Adding interactivity with JavaScript
- Testing and documenting accessibility with Lighthouse
- Deploying a site and keeping a project organized in Git and GitHub

## Contact

**Ben Weigle**
Information Science student, Michigan State University

- Email: [weiglebe@msu.edu](mailto:weiglebe@msu.edu)
- GitHub: [github.com/weiglebe](https://github.com/weiglebe)

---

&copy; 2026 Benjamin Weigle
