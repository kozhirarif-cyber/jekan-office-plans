# Jekan Office Plan

Floor plan, interior design and interactive 3D model of the office apartment:
1220 × 520 cm, 63.44 m² including the balcony.

## Live links

| Page | Link |
|---|---|
| **3D model** | https://claude.ai/artifact/RikmKY5T9tn9a6WnYUvh89 |
| Sofa blueprint | https://claude.ai/artifact/7JWnKgaz1aCWnTEXVZLNCp |
| Floor plan | https://claude.ai/artifact/F41At3jkpa9ow7bgESErc9 |

These are private to the owner until shared from the page's **Share** button.

Once GitHub Pages is switched on for this repository (see below), the same pages are also at:

- https://kozhirarif-cyber.github.io/projects/JekanOfficePlan/ (start page)
- https://kozhirarif-cyber.github.io/projects/JekanOfficePlan/3d-model.html

## Files

| File | What it is |
|---|---|
| [`3d-model.html`](3d-model.html) | The interactive 3D model, as one self-contained HTML file |
| [`DESIGN.md`](DESIGN.md) | All the design details: apartment, rooms, the three designs, furniture sizes, finishes, lighting, controls |
| [`HOW-IT-WAS-MADE.md`](HOW-IT-WAS-MADE.md) | How the HTML file was built: tools, plan-to-3D mapping, furniture system, sun, testing, change history |
| [`floor-plan.html`](floor-plan.html) | The 2D floor plan with room sizes, walls, glass and doors |
| [`floor-plan.md`](floor-plan.md) | The floor plan's measurements and decisions in text |
| [`sofa-blueprint.html`](sofa-blueprint.html) | Measured blueprint of the L-shaped sofa with chaise |
| [`index.html`](index.html) | Start page linking to the pages above |
| [`SESSION-NOTES.md`](SESSION-NOTES.md) | Where everything is, what is left to do, and the prompts used |

## Viewing the HTML files

GitHub shows `.html` files as code. To see them as pages:

- **Live link:** use the links above.
- **On your computer:** open the file on GitHub, click **Download raw file**, then double-click
  the downloaded file. The 3D model needs an internet connection, because it loads three.js
  from a CDN.
- **GitHub Pages:** GitHub Pages works on a public repository, or on a private one with a paid
  GitHub plan. Once this folder is on the `main` branch, go to **Settings › Pages**, choose
  **Deploy from a branch**, branch `main`, folder `/ (root)`, and save. The pages are live a
  minute or two later at the addresses above. The `.nojekyll` file at the root of the
  repository makes GitHub serve the files as they are.

## Editing

- **On github.com:** open a file, click the pencil icon, edit, then **Commit changes**.
- **Floor plan sizes:** edit the `ROOMS`, `WALLS`, `GLASS` and `DOORS` lists at the top of the
  `<script>` in `floor-plan.html`, and keep `floor-plan.md` in step.
- **3D model:** see section 10 of [`HOW-IT-WAS-MADE.md`](HOW-IT-WAS-MADE.md).
- **Larger changes:** ask Claude Code to make them in this repository.

Changes you make inside the 3D model (moving furniture, choosing a sofa) are saved in your
browser only. They are not written back to the file here.

## Still to confirm

- The restroom's width.
- The balcony depth, assumed to be 100 cm.
- Where the toilet and washbasin go.
