# Kitsune Phase 1 — public review site

This repository publishes only the generated Kitsune Phase 1 review package. The authoritative source, engineering history, and working repository remain private in `steve-gibbons/road-rocket`.

The site is deployed from the latest approved GitHub Actions artifact from the private source repository. It contains provisional design-development geometry, not production CAD.

## One-time setup

Add a repository Actions secret named `SOURCE_REPO_TOKEN`. It must be a fine-grained GitHub personal access token scoped to the private `road-rocket` repository with **Actions: read-only** permission. The publisher also refreshes automatically once daily from the latest successful source build. You can run the **Publish Kitsune review site** workflow manually from the Actions tab for an immediate refresh.

The workflow downloads the approved generated artifact and deploys its contents to GitHub Pages. It does not copy source code or engineering history.


On iPhone/iPad, use the embedded model viewers in Safari or the matching USDZ Quick Look links. GLB is an interchange format for compatible 3D software; iOS Files may display a blank preview for GLB and no dedicated GLB app is included.


## Rolling-package envelope study

The review site also publishes a separate Apple Quick Look USDZ study of four provisional tyre-envelope cylinders. It is based on assumed Rev F.1 package references (26 in nominal diameter; 61.5/59.5 in front/rear track; 10.8/12.4 in envelope width). It is not a selected wheel/tire package and does not validate wheel-arch or suspension clearance. Open it from the **Rolling-package envelope study** section on the review page.


## Component-separated assembly

The latest published review package includes `kitsune-phase-1-assembly.usdz`: a single Quick Look scene with the Rev 01 body envelope and four separate assumed tyre-envelope components. The body is uncut and the tyre cylinders overlap it intentionally. This is a visual composition study, not a wheel-arch, suspension, or clearance validation. Open it from the **Component-separated visual assembly** section of the review site.


## Side-glazing styling study

The latest component-separated assembly includes two planar side-window styling skins traced from the Rev 3 hardtop side illustration. They are separate from the body and use a blue-grey display material. The trace is mapped to the provisional side envelope and is not a calibrated glass design: no thickness, curvature, optical properties, or fit validation is represented. The body envelope remains unchanged.


The side-glazing and door-seam traces are now placed against the provisional transverse section at their actual vertical stations, with a small outward offset to keep them visible. This corrects the previous fixed lateral placement, which could bury the traces inside the body envelope. It remains a styling placement correction, not a cut aperture or validated glass surface.


## Door shut-line styling study

The latest assembly adds separate narrow ribbons for the illustrated front and rear door shut lines on both sides of the car. These are traces from the Rev 3 side illustration, displayed as distinct components so they can be reviewed independently of the body envelope. They do not define panel gaps, hinges, latches, door openings, or production body-panel geometry. The glazing and shell remain provisional.


## Front-windscreen styling surface

The latest USDZ assembly includes a separate front-windscreen surface located from the Rev F.1 Kitsune cabin hard points: H-point at X=63 in, windscreen base at H−22 in, and header at H+1.5 in. The Z stations come from the current provisional side envelope. The surface is a planar grid with no thickness, compound curvature, optical properties, or fit validation. It is a hard-point-based placement study, not finished glass geometry.


## Rear-windscreen styling surface

The current assembly includes a separate planar-grid rear glazing study spanning the provisional roof rear-break and deck-transition stations (X=84.0 to 108.5 in). These endpoints are styling assumptions, not Rev F.1 hard points. The surface has no thickness, compound curvature, optical properties, or fit validation. It is independently addressable in the USDZ so its extent and placement can be reviewed separately from the body and front windscreen.


## Unified Rev 01 component review

The active Rev 01 viewer and Quick Look link use the component assembly, not the older envelope-only export. The source build emits the USDZ scene and consolidated GLB, OBJ, STL, and orthographic preview from the same component geometry. The USDZ keeps the body, assumed tyre envelopes, side-window skins, front/rear windscreen grids, and door shut-line ribbons as separate mesh components; the interchange formats consolidate those same components. The frozen baseline remains unchanged.

This corrects a previous publication mismatch in which only the assembly USDZ contained the styling components while the Rev 01 browser model and mesh downloads still showed the older envelope-only geometry. The glazing and seam features are still provisional surface studies, not cut body openings or engineered panel gaps. The body remains uncut and tyre envelopes are not clearance-validated.
