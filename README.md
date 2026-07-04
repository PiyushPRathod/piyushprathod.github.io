# Piyush Rathod — Portfolio

Personal portfolio site. Built to support job applications for Senior Java Full Stack / AI Engineering roles.

**Live site:** [add your deployed URL here once you deploy it]

## What's on it

- Summary and current status (open to work)
- Work experience — Quest Consulting, SUNY Binghamton, Vodafone Italia
- Projects — with links to the actual GitHub repos
- Skills, grouped by category
- Education
- Downloadable resume (PDF)
- Contact links (email, LinkedIn, GitHub)

## Tech stack

- HTML5, CSS3, vanilla JavaScript — no framework, no build step
- Fonts: Space Grotesk, Inter, JetBrains Mono (Google Fonts)
- No backend, no database — fully static

## Folder structure

```
portfolio/
├── index.html                        # entire site — markup, styles, and script in one file
├── assets/
│   ├── profile.jpg                   # profile photo
│   └── Piyush_Rathod_Resume.pdf      # downloadable resume
└── README.md
```

## Run it locally

No install, no dependencies. Either:

- Open `index.html` directly in a browser, or
- Serve it locally so relative asset paths behave the same as in production:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

Static site — deploys anywhere that serves HTML. Tested paths:

- **Vercel:** import this repo at vercel.com/new, or drag the folder into vercel.com/new — auto-detected as static, no config needed.
- **Netlify:** drag the folder onto app.netlify.com/drop.
- **GitHub Pages:** enable Pages on this repo, source = `main` branch, root folder.

## License

Personal project — content and resume data belong to Piyush Rathod. Code structure is free to reference.

## Contact

- Email: piyush17rathod@gmail.com
- LinkedIn: [linkedin.com/in/piyush-p-rathod](https://www.linkedin.com/in/piyush-p-rathod/)
- GitHub: [github.com/PiyushPRathod](https://github.com/PiyushPRathod)
