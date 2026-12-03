# Khalil Lee’s personal site

An English-language robotics homepage, project portfolio, technical notes, and printable résumé. The site runs on GitHub Pages with no build or dependencies.

| Page | Source |
| --- | --- |
| About and selected projects | `index.html` |
| Full project descriptions | `projects/index.html` |
| Technical notes | `notes/index.html` |
| Résumé | `resume.html` |
| Downloadable résumé | `assets/boyu-li-resume.pdf` |
| Chinese résumé | `resume-zh.html` |
| Downloadable Chinese résumé | `assets/boyu-li-resume-zh.pdf` |

To preview locally, run `python3 -m http.server 8000` from the repository root and open <http://localhost:8000>. GitHub Pages serves the root of the `main` branch at <https://vanstrong12138.github.io/>.

Project illustrations are taken from the associated GitHub repositories: [PiPER RL](https://github.com/vanstrong12138/Piper_rl/blob/main/xml/agilex_piper/piper.png), [Robotic Arm Kinematics](https://github.com/vanstrong12138/robotic_arm_kinematics/blob/main/img/viusalize_maker.png), and [GraspGen](https://github.com/vanstrong12138/GraspGen/blob/main/doc/image-10.png).

The print stylesheet hides the extended web content. To update the English download, use **Print résumé** with A4 paper and browser headers and footers disabled. To regenerate the Chinese download, render the Chinese page with static Noto Sans SC TrueType fonts at weights 400 and 700 and confirm that the exported PDF embeds those fonts. Open it in Apple Preview and check the Chinese text before replacing the PDF.
