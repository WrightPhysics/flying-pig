# flying-pig

Classroom simulation for Richard Wright's Advanced Physics class (central force particle model, the practicum "Oh no, our clock, it's broken!" (6.6 in the 2026-27 unit file)): a battery-powered flying pig on a string flies in a horizontal circle (a conical pendulum). It goes with the revised practicum page in `../cfpm-flying-pg/` and with the earlier circular-motion sims (bowling-ball-taps, newtons-cannon, slippery-seat, turning-car).

The point of the sim is **choosing a useful perspective**: the FBD is only easy when you look along the pig's velocity (head-on or from the rear), so the hanger, the center of the circle and the pig are in the plane of the page.

Published: repo `WrightPhysics/flying-pig`, GitHub Pages from `main` (root), live at https://wrightphysics.org/flying-pig/, with a card in `WrightPhysics/wrightphysics.github.io`.

## How the project works

- Everything is in **one file: `index.html`**, with inline CSS and JS and no build step. The only outside dependency is Google Fonts.
- Commit and push only when Richard asks.

## Model (SI, g = 10 N/kg to match class)

- Inputs: string length L (50 to 250 cm, about floor to ceiling), the pig's speed v (its motor sets it), mass m (50 to 300 g). Defaults are the worksheet's Extra Practice: L = 110 cm, v = 3.09 m/s, m = 127 g, which give θ = 49°, r = 83.0 cm, h = 72.2 cm, F_TPS = 1.94 N, ΣF = 1.46 N, 10 circles = 16.88 s.
- θ comes from v² = g L sin²θ / cosθ (bisection). The speed slider's max follows L so θ stays at or under 70°.
- r = L sinθ, h = L cosθ, F_T = mg / cosθ, ΣF = mg tanθ, T = 2πr / v (= 2π√(h/g), no mass).
- 3D coords: X right, Y up (0 at the hanger), Z toward the viewer. The pig goes counterclockwise seen from above (X = r cosφ, Z = -r sinφ), so at φ = 0 it is at the right edge flying away from the viewer.
- **Pig's position** slider (0 to 359°, 0° = right edge, counterclockwise seen from above) and A/B/C/D buttons (A front 270°, B right 0°, C back 90°, D left 180°, the same letters as the practicum's Choose a Perspective question) set φ and pause the pig; the slider follows the pig while it flies. Faint A to D labels sit on the room view's circle (toggle).
- **Fly 10 laps** starts from φ = 0 and runs an on-screen stopwatch on the sim clock (so it is right in slow motion too) until φ has gone 20π.
- **Cut the string**: the pig keeps its velocity and falls (projectile) to the floor 2.7 m below the hanger.
- **Hide the times** replaces the period and 10-circle tiles with "?" for use during the practicum.

## Start screen and modes

The page opens on a start screen with three cards (in this order): **Practicum**, **Sandbox**, **Practice**. `?mode=practicum|sandbox|practice` opens a mode directly (the old `?practicum` still works); "Change mode" in the header returns to the start screen. Rail pieces carry `data-modes="..."` and are hidden unless the current mode (or the tag `solved`, for a solved/revealed practice problem) is listed. Hidden controls count as off (`on(id)`).

- **Practicum**: nothing may give the answer away, so the side view is titled just "Side view" here (not "from behind the pig / looking along v"); the hint says to use the slider or A–D buttons (the canvas cannot be dragged). The pig only; one fixed, generic set-up (L = 2.0 m, θ = 30°, not the classroom pig's), with the room view zoomed to fit (RV.S = min(255/(r+0.35), 470/(h+0.35r+0.3)) px/m, about 189) and no floor or shadow; no sliders, number tiles, angle number, L/r/h labels, VAD, force arrows (only v), useful-plane shading, Fly 10 laps or Cut the string. Not real time: every lap takes `SLOW_LAP` = 6 s on screen, and the room view says so. A student can still pick another mode from the start screen.
- **Sandbox**: everything (L/speed/mass sliders, a toy picker, tiles, all vectors, VAD, labels, Fly 10 laps, Cut the string), in real time.
- **Practice**: no toy picker; every "New problem" picks a different toy at random (pig P, airplane A, bat B, space shuttle U; these letters go in the force names, e.g. F_TAS, F_gBE) and one of three types with random values (mass from the toy's range, g = 10 N/kg):
  - A: m, L, r given; find F_T and the time for 10 circles.
  - B: m, L, θ given; find ΣF and v.
  - C: m, r and the time for 10 circles given; find L and F_T (the set-up is rebuilt from the rounded time so the givens agree).
  Worked solutions follow the handout: ΣF = ma with a = v²/r, similar triangles (ΣF/F_g = r/h, F_T/F_g = L/h), solved with variables first, then numbers. Answers count within 2%. The side view shows only the givens (unknowns as "?"), the animation is not real time, and only v is shown until the problem is solved or "Show solution" is used; then real time, all vectors, all labels and Fly 10 laps unlock. The header message after solving (or Show solution) depends on the type (`NEXT`): A compare the stopwatch with their 10-circle time, B turn on ΣF and the VAD, C the side view now shows L and the stopwatch should match the given time.

## Views (canvas 1100 x 640)

- **Toys** (`toy3D`): each toy is a small 3D model in its own frame (forward = v, up = along the string so it banks, side = forward x up), sizes in metres exaggerated about 1.3x, built from ellipsoids (convex hulls of projected points), flat polygons and lines. It is drawn through each view's projection `proj(point) -> [x, y, depth]` back to front, so the same model turns and banks in all three views. Pig: flapping feathered wings, ears, legs, curly tail. Airplane: yellow, gray wings, spinning propeller. Bat: dark, flapping scalloped wings, ears. Shuttle: white, delta wings, fin, black nose and engines.
- **From where you stand** (left): the toy's own shape is drawn from a level viewpoint (no depth squash) around its projected spot, so at D it is exactly head-on (front and back legs lined up, head on the body's axis) and at B exactly from behind; with the room's full 20° look-down, its face slid off its banked body and it looked turned. Fixed perspective for everything else, x = X·S, y = -Y·S + 0.35·Z·S (S = 140 px/m, zoomed out in sandbox and practice when a long string makes the circle or the floor not fit). Vectors are 3D vectors pushed through the same projection, so they look distorted at the front and back of the circle. "The useful plane" shades the vertical plane through the hanger's axis and the pig.
- **Side view, from behind the pig** (top right): the camera looks along v, so the cone's triangle is always flat with the center to the left. Scale zooms to fit (min(185, 215/h, 340/(r+0.2)) px/m). FBD: F_gPE is 42 px and the others scale with it; v is ⊗ (into the page). Optional VAD (F_TPS, then F_gPE tip to tail, ΣF⃗ in orange along the bottom: the same right triangle as L, h, r; it shrinks at wide angles) and L/r/h labels.
- **Sandbox layout**: the top view is off by default ("Top view" checkbox), so the side view gets the whole right column (scale up to 300 px/m, cone centred vertically, bigger arrows and VAD). Practicum and Practice always show all three views.
- **Top view** (bottom right): the toy is drawn level (no bank) because a 30 to 50° bank seen from above looks like the toy has flipped onto its side; the side and room views keep the bank. the circle, the string from the hanger (over the center), v on the tangent, ΣF⃗ toward the center; after a cut, the straight path and the landing spot.
- Font: Atkinson Hyperlegible, with the digits 0-9 taken from Source Sans 3 (a Google Fonts text= subset) because Atkinson's slashed zero made "40" read as "49" at canvas sizes.
- Colors: v green, F_gPE blue, F_TPS purple, ΣF orange, a red (a starts at the toy's center like ΣF, on top of it, drawn 0.7 as long).

Keys: Space play/pause, R reset, L fly 10 laps (when shown), C cut the string (sandbox).
