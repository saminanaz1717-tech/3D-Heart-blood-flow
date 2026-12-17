# Heart Flow Atlas

An interactive 3D teaching tool that shows how blood moves through the human heart. It opens on a whole-body anatomy view with a beating heart at true size. Click the heart to open a detailed 3D model and follow the blood through every chamber and valve.

> **For study only.** This is a simplified teaching model. It is not for diagnosis or treatment.

## Features

- **Whole-body start view:** an anatomy illustration placed in 3D space, with a pulsing heart and blood dots running along the drawn arteries and veins. Click the heart to open the detailed model.
- **Detailed heart model:** four chambers, four valves, the great vessels, and both circuits (lungs and body). Blood particles show the direction of flow.
- **Learn tab:** a guided path through the blood's route in numbered steps, with a "Show whole loop" view and a guided tour.
- **Cycle tab:** the cardiac cycle with heart-rate-dependent timing, valve opening and closing, heart sounds (S1/S2) and a live scrolling ECG.
- **Conditions tab:** atrial septal defect, ventricular septal defect, mitral stenosis, aortic stenosis and a blocked left anterior descending (LAD) coronary artery. Each one changes the blood flow, the heart and the ECG.
- **Coronary arteries:** the heart's own blood supply, with a muscle-at-risk view for the LAD blockage.
- **Quiz tab:** questions that jump the model to the relevant view.
- **Labels:** the labels in the heart view show only the major structures by default, with an "All labels" option.
- **Limitations and sources panel:** states what the model simplifies and carries a "Clinical review" status line.
- **Responsive:** works on phones (portrait and landscape), tablets, laptops and ultra-wide screens. It follows the system light or dark theme and respects reduced-motion settings.
- **Keyboard access:** the heart button is focusable, the left and right arrow keys move between steps, and Escape returns to the whole body.

## How to use it

| Action | What it does |
| --- | --- |
| Click or tap the beating heart | Opens the detailed model |
| Drag / pinch / scroll | Rotate and zoom (the whole-body picture only tilts slightly) |
| **Whole body** button or `Esc` | Returns to the whole-body view |
| **Zoom to chest** | Switches between the full body and a chest close-up |
| `←` / `→` | Previous or next step |

## Run it locally

No build step is needed. Download or clone the repository, then open `index.html` in a modern browser.

```bash
git clone <your-repo-url>
cd heart-flow-atlas
# open index.html in your browser, or serve the folder:
python3 -m http.server 8000   # then visit http://localhost:8000
```

An internet connection is needed the first time, because the page loads these from CDNs:

- [Three.js](https://threejs.org/) r128 (cdnjs)
- Google Fonts: Newsreader, Schibsted Grotesk and JetBrains Mono

A browser with WebGL is required. If WebGL is not available, the page shows a message instead of the model.

## Project structure

```
heart-flow-atlas/
├── index.html   # page structure and text
├── style.css    # design tokens, light/dark themes, responsive layout
├── app.js       # 3D scene, blood-flow simulation, ECG, quiz, whole-body view
└── README.md
```

`app.js` also contains the whole-body anatomy picture, embedded as a base64 WebP image.

## How it works

- **Rendering:** Three.js with custom see-through glass shaders for the heart and vessels, and instanced meshes for the blood particles.
- **Flow:** particles follow curve paths that open and close with the valves. For the septal defects, some particles take a shortcut path across the hole.
- **Cardiac cycle:** a single phase clock (start of ventricular systole = 0) drives the valves, particles, ECG and sounds. The timing is derived from the heart rate.
- **ECG:** drawn on a canvas from time-based waveforms, with a different waveform for each condition.
- **Whole-body view:** a flat anatomy picture in the 3D scene at about true scale (1 unit is about 3.4 cm), with the heart at the origin and a camera fly-in when you open it.

## Limitations

- The model is schematic. Chamber positions, sizes and wall thicknesses are simplified, and the detailed heart opens larger than life so the chambers are readable.
- The whole-body view is a flat illustration of a general adult man. It is not to the exact proportions of any patient. The blood dots follow the vessels drawn in the picture only approximately.
- The five conditions are simplified teaching examples. Real patients vary a lot.
- The 3D view has been checked only with automated tests of the page logic and layout. Please check it on your own devices.
- **Clinical review: pending.** Nobody with clinical credentials has reviewed this content yet. Update this line when a reviewer signs it off.

## Credits and licence

- **Whole-body picture:** supplied by the project owner (file name `Man_shadow_anatomy.jpg`). **Check its licence and add the correct credit line here before publishing.**
- Three.js is released under the MIT licence.
- Fonts are from Google Fonts and licensed under the SIL Open Font License.
- **Project licence:** *add your chosen licence here (for example MIT) and a `LICENSE` file.*

## Author

Samina Naz
