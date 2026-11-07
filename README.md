# Hudson Reeves | Engineering Portfolio

[hootsoon.github.io](https://hootsoon.github.io/)

My engineering portfolio, covering robotics, embedded systems, circuit design, and simulation. The homepage gives a short overview of each project, with separate pages for the technical details, photos, code, and supporting documents.

## Website organization

| Path | Purpose |
| --- | --- |
| `index.html` | Homepage, background, skills, and project cards |
| `projects/` | Individual project pages |
| `assets/css/` | Homepage and project stylesheets |
| `assets/js/` | Copy buttons and legacy URL redirects |
| `assets/images/` | Photos and graphics, grouped by project, plus profile images and logos |
| `assets/documents/` | PDFs and other supporting documents |
| `docs/` | Maintenance notes |

The project pages cover AVC 2024–2026, AVC ARKOV, the RoArm inverse kinematics solver, `roarm_cpp_lite`, NASA Trick simulation work, PCBs, telemetry, and model rockets.

The root `project-*.html` files redirect older links to the pages in `projects/`.

## Design and maintenance

The site uses a paper-and-grid background, serif headings, monospace labels, and navy accents. Project pages follow the same general layout, with room for diagrams, equations, code examples, and test results.

Content is written directly in HTML, with CSS kept under `assets/css/`. Some related pages share a stylesheet. Images and documents stay in their project folders so the page files remain easy to navigate.

When adding a project, start with an existing page, update its content and asset paths, and add a card to the homepage. Keep the distinction between work in progress and tested results clear.

## Hosting

The site is hosted on GitHub Pages using static HTML, CSS, and JavaScript. There is no build step. The `.nojekyll` file lets Pages serve the files directly.

For a local preview, run this from the repository folder:

```sh
python3 -m http.server 8000
```

Then open [localhost:8000](http://localhost:8000/).

Outstanding uploads and links are tracked in [docs/maintenance.md](docs/maintenance.md).
