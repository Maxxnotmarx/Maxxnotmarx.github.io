# Maxxnotmarx.github.io

Each project has its own folder and public URL. The site root redirects to MobileWeave.

| Project | Paper | Source |
| --- | --- | --- |
| [MobileWeave](https://maxxnotmarx.github.io/MobileWeave/) | Program-First Synthesis of Dependency-Linked Tasks for Training Mobile GUI Agents | [Files](./MobileWeave/) |
| [Dental-TriageBench](https://maxxnotmarx.github.io/Dental-TriageBench/) | Benchmarking Multimodal Reasoning for Hierarchical Dental Triage | [Files](./Dental-TriageBench/) |

## Add a project page

1. Create `ProjectName/index.html` at the repository root. Use the exact spelling and capitalization you want in the published URL.
2. Keep the page's CSS and images in `ProjectName/static/`. Use relative paths such as `static/css/index.css` and `static/images/overview.webp`. Use the full public URL for social preview images.
3. Add a row to the table above. From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1` and check `http://127.0.0.1:8000/ProjectName/`.
4. Push the project folder and README to `main`. After the Pages deployment finishes, check `https://maxxnotmarx.github.io/ProjectName/`.

The root `.nojekyll` applies to all project folders. Keep each project's website here and leave Pages disabled in any separate code repository with the same name.
