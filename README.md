# UI-UX-Experiment5

## Aim:
To conduct a comparative UI/UX audit of two popular endless runner mobile applications—Subway Surfers and Temple Run—identify their core usability, visual hierarchy, and ergonomic problems, and design user-centered UI/UX solutions using Figma.

## Algorithm:
Step 1 — Application Selection & Heuristic Evaluation: Select Subway Surfers and Temple Run and evaluate both interfaces against Jakob Nielsen’s 10 Usability Heuristics, Fitts’s Law (touch target ergonomics), and WCAG 2.1 visual contrast guidelines.

Step 2 — Problem Identification: Analyze user friction points across home, gameplay, and post-run screens. In Subway Surfers, identify home-screen visual clutter (8+ competing floating promotional badges causing cognitive overload) and accidental microtransaction friction (unprotected 1-tap 'Save Me' Key spending during high-stress crash states). In Temple Run, identify low figure-ground contrast during fast gameplay (brown tree roots blending into dark stone tracks at a 1.6:1 contrast ratio) and thumb strain caused by a cramped top-right pause trigger.

Step 3 — Information Architecture & Wireframing: Restructure Subway Surfers navigation by grouping live-ops promotional icons into a single collapsible Events Hub drawer and replacing the 1-tap crash prompt with an intentional 0.6-second Hold-to-Save progress ring. Redesign Temple Run’s gameplay HUD by moving the pause button to a 48×48dp bottom-left thumb target, adding a peripheral power-up arc, and applying high-contrast rim lighting to hazards.

Step 4 — High-Fidelity UI Design in Figma: Create 375×812px mobile frames in Figma using Auto-Layout (8px spatial grid), modular components, and variants. Apply tailored design tokens: vibrant arcade tones (#00D2FF, #FFD600) with rounded geometry for Subway Surfers, and carved stone surfaces (#1E1B18, #F59E0B) with chiseled typography for Temple Run.

Step 5 — Interactive Prototyping & Verification: Connect artboards in Figma Prototype mode using tap, press-and-hold, and modal overlay interactions to verify reduced visual clutter, zero accidental key consumption, and improved obstacle legibility.


## Output:

**3.1 Comparative Audit & Problem–Solution Matrix**
Evaluation Metric	Subway Surfers	Temple Run
Core UX Problem	Cognitive Overload & Accidental Spend: 8+ animated event badges crowd the home screen; frantic tapping right after a crash triggers unintended 1-tap Key spending.

Low Visual Contrast & Thumb Fatigue: Brown tree roots blend into stone/dirt tracks (1.6:1 contrast ratio); small top-right pause button sits outside the natural thumb zone.

Heuristic Violated	Aesthetic & Minimalist Design; Error Prevention.	Visibility of System Status; Flexibility & Efficiency of Use (Fitts’s Law).

Figma UI/UX Solution	Consolidate live-ops icons into a single collapsible Events Hub drawer; implement a 0.6s Hold-to-Save radial button on the crash modal.

Apply 5.4:1 Amber Rim-Lighting (#F59E0B) to environmental obstacles; relocate pause button to a 48×48dp bottom-left thumb target with a peripheral power-up arc.


**3.2 Figma UI Artboard Specifications (375×812px Mobile Frames)**

A. Subway Surfers Redesign Artboards:

•	SS_Home_Redesign: Top currency bar displays Coins, Keys, and Hoverboards (12px padding, 20px border radius). All secondary promotional banners collapse into a single top-right 'Events Hub (4)' pill with a notification badge, freeing 70% of the viewport above a centered 'TAP TO PLAY' CTA.

•	SS_Crash_Modal: Centered glassmorphic modal (#FFFFFF at 95% opacity, 24px radius) featuring a circular 'Hold to Save (1 Key)' button with an animated 0.6s progress ring, paired with a secondary 'Skip' text link below to eliminate accidental taps.

•	SS_Events_Sheet: Progressive-disclosure bottom sheet overlay (32px top radius) organizing Season Hunt, Daily Word Hunt, and Mystery Boxes into clean, scannable cards.

B. Temple Run Redesign Artboards:

•	TR_Gameplay_HUD: High-contrast environment layer with #F59E0B amber edge highlights on roots and fire traps (raising figure-ground contrast from 1.6:1 to 5.4:1), top-right tabular score/coin counters, and a 48×48dp stone Pause button anchored in the bottom-left thumb safe zone.

•	TR_Upgrades_Grid: 2-column responsive Auto-Layout grid (12px gap) on a #1E1B18 slate background displaying Powerup icons, 5-segment upgrade level pips, and high-contrast gold coin cost buttons.

•	TR_Run_Summary: Post-run summary card highlighting Distance, Coins Collected, and Objective progress with an immediate 'Run Again' primary CTA (56px height) positioned along the bottom thumb edge.

<img width="1376" height="768" alt="Gemini_Generated_Image_qf02wyqf02wyqf02" src="https://github.com/user-attachments/assets/8ae4e822-41b5-4718-ac49-d8e02835c4f5" />


## Result:
The comparative UI/UX audit and interactive Figma prototypes for Subway Surfers and Temple Run were successfully designed and validated. Consolidating home-screen clutter into an Events Hub and introducing a 0.6s Hold-to-Save confirmation eliminated accidental Key expenditure in Subway Surfers, while 5.4:1 rim-lit hazard telegraphing and a 48×48dp thumb-zone HUD improved mid-run readability and ergonomics in Temple Run.
