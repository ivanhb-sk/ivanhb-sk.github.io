# ivanhb-sk.github.io

Portfolio of Ivan Hurtado Barón. Jekyll 4.3 site, deployed to GitHub Pages from [`.github/workflows/jekyll.yml`](.github/workflows/jekyll.yml).

Live URL: [https://ivanhb-sk.github.io](https://ivanhb-sk.github.io)

In the repository **Settings → Pages**, set the source to **GitHub Actions** only. The last push also triggered GitHub’s legacy “pages build and deployment”. This repo does not change that setting.

## Local preview

Ruby and Bundler:

```bash
bundle install
bundle exec jekyll build
bundle exec jekyll serve
```

Open [http://localhost:4000](http://localhost:4000).

## Pages

- `/` — home
- `/projects/` — case studies
- `/projects/:name/` — one case study, from `_projects`
- `/motion/` — reel and clips
- `/experience/` — roles, education, CV placeholder
- `/es/acreditacion/` — Spanish accreditation map

## Adding a case study

Add a Markdown file in `_projects`. The layout `_layouts/project.html` reads the front matter: title, company, year, role, `featured`, `order`, `ucs`, tools, and the sections Brief, Role, Process, Output, Results, and Evidencia. Set `featured: true` to show it on the home page.

Tag units with their official codes (`UC0696_3`, and so on). `/es/acreditacion/` lists every unit and links the projects that carry that code. A unit with no project stays as “pendiente”.

Gallery items live in `gallery:`. Use `kind: image` or `kind: video`, a `src`, and `alt`. Leave `src` empty to show a “Content coming” slot. Video items accept an mp4. The Motion page also accepts a YouTube or Vimeo id in `_data/clips.yml`.

## CV

Do not commit a CV that still has placeholder contact fields. When a public PDF is ready, add it at `assets/downloads/ivan-hurtado-cv.pdf` and point the Download CV button on `/experience/` at that file.

## Amazon files

Images and videos under `assets/images/amazon/` and `assets/video/amazon/` come from the previous public portfolio at [ivanhurtadosk.wixsite.com/my-site](https://ivanhurtadosk.wixsite.com/my-site).

The homepage reel is off until `reel` in `_config.yml` is an mp4 path, for example `/assets/video/reel/showreel.mp4`. While that value is blank, Home and Motion render no player, frame, or poster.
