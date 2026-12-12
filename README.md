# Matthew Magnan — Portfolio Website

My personal portfolio site. It shows my projects, programming skills, work experience and background. I'm a fourth-year Computer Science student at UPEI looking for summer and entry-level technical roles.

**Live site:** https://matt-mgn.github.io/github-portfolio/

![Preview of the portfolio website](images/portfolio-preview.png)

## Features

- **Responsive layout** that works on desktop, tablet and phone, built with CSS Grid, Flexbox and media queries
- **Sticky navigation** with smooth scrolling between sections. I wrote a custom eased scroll animation that stops if the visitor scrolls on their own.
- **Scroll progress bar** at the top of the page
- **Sections that fade in** as you scroll down, using the `IntersectionObserver` API
- **Accessibility:** semantic HTML, ARIA labels, alt text on images, visible keyboard focus styles, and support for the `prefers-reduced-motion` setting
- **No frameworks or build step:** a single HTML file with plain CSS and JavaScript, so it loads fast and is easy to host anywhere

## Sections

| Section | What it shows |
|---|---|
| Projects | Urban Growth (CNN land-use mapping), Animal Faces (PCA from scratch), this website, and Image-to-ASCII |
| Skills | Languages and tools (Java, Python, C, Linux shell, HTML, CSS, JavaScript, SQL, SQLite, Excel), plus online courses I completed on my own |
| Experience | Work history and the skills I used in each role |
| About | My background, academics, varsity basketball and languages |
| Contact | Email, GitHub and LinkedIn |

## Built with

- HTML5
- CSS3 (custom properties, Grid, Flexbox, media queries)
- JavaScript (vanilla, no libraries)
- GitHub Pages for hosting

## Running it locally

```bash
git clone https://github.com/Matt-mgn/github-portfolio.git
cd github-portfolio
```

Then open `index.html` in any browser. Nothing needs to be installed.

## Repository layout

```
.
├── index.html    # the whole site: markup, styles and scripts
├── images/       # project screenshots, skill icons and award image
└── README.md
```

## Deployment

The site is hosted for free with GitHub Pages (**Settings → Pages → Deploy from a branch → main / root**). Every push to `main` updates the live site automatically.

## Contact

- Email: matthew.magnan.05@gmail.com
- LinkedIn: [linkedin.com/in/matthew-magnan](https://www.linkedin.com/in/matthew-magnan/)
- GitHub: [github.com/Matt-mgn](https://github.com/Matt-mgn)
