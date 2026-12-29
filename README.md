# Shri Harsan M, portfolio

A black-and-white portfolio built as one HTML file with no framework and no build step.

[![Portfolio Live](https://img.shields.io/badge/Portfolio-Live-brightgreen)](https://shriharsan64k.github.io)

Live site: https://shriharsan64k.github.io

## What's on the page

- **Hero:** the name is made of small balls that fall, bounce and settle into place. Move the cursor over it to scatter them. Click it to drop them again.
- **Journey:** my roles as a commit log. Click a commit to read what I did there.
- **Stack:** what I work on, a terminal that replays a GrOUND run, and the tools I use.
- **Projects:** a 3D carousel you can drag, swipe or step through with the arrow keys. The project under the carousel shows the details and a link to the code.
- **Awards:** hackathon results, certificates and a few quotes I keep.
- **Contact:** email, GitHub, LinkedIn and LeetCode.
- **Sound:** off until you turn it on in the top bar. The block-game style effects are synthesised in the browser, so there are no audio files.

It works from 320px phones to 4K screens, respects `prefers-reduced-motion`, and the canvas stops drawing when nothing is moving.

## Run it

Open `index.html` in a browser. To serve it locally:

```bash
python3 -m http.server 8000
```

## Edit the content

Roles, projects, awards, certificates and quotes are plain arrays near the bottom of `index.html` (`jobs`, `projects`, `wins`, `certs`, `quotes`). Change them there.

## Files

- `index.html`: the whole site
- `Shri_Harsan_Resume.pdf`: the résumé linked from the top bar
- `og-image.png`: the preview image for shared links

## License

MIT, see `LICENSE`.
