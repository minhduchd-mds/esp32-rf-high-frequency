# Project 2027 showcase — RF Observatory

## Product story

**A receive-only scientific instrumentation workspace** for visualizing and comparing observation data. The portfolio demonstrates a software research interface; it must not suggest verified physical observation, calibrated hardware or capabilities beyond passive observation.

| Evidence | Status |
|---|---|
| Browser console, visualizations, simulated and imported data, session comparison and export | Implemented software; see [browser entry point](../web/index.html) |
| Software version | 0.10.0 in [package.json](../package.json) |
| Local read-only console | Documented software; physical device operation is unverified |
| Main CI host, browser and firmware checks | Successful for the inspected Dec 26 main commit; see [Actions](https://github.com/minhduchd-mds/esp32-rf-high-frequency/actions) for current results |
| Physical observation, calibrated measurement and usability outcomes | Not established |

## Portfolio structure

1. Concise editorial hero emphasizing passive scientific visualization; “Software research prototype” badge.
2. Show an original abstract spectrum illustration or independently captured screenshot labeled **SIMULATED DATA**.
3. Explain the user journey: choose a sample, explore a visualization, compare records. Show status and provenance before interpreting a chart.
4. Link to the existing README and CI for implementation evidence; keep hardware claims separate.
5. Keep the portfolio read-only. No new acquisition code, hardware configuration, operational controls, or expansion of RF functionality belongs in this showcase.

## UI priorities

The current scientific console has substantial information density, a dark background and a long action toolbar. A light editorial landing page can contextualize the dark console without degrading its chart contrast. Avoid overwhelming users with unrelated technical controls; use a clear product hierarchy, restrained blue accent, legible labels, non-color status cues and a visible data source. Use synthetic project visuals only, never measurements or attribution that have not been verified.

## OMUI Cloud Blue — proposed visual direction, not an implemented application screen

Apple's guidance on [materials](https://developer.apple.com/design/human-interface-guidelines/materials), [typography](https://developer.apple.com/design/human-interface-guidelines/typography), [buttons](https://developer.apple.com/design/human-interface-guidelines/buttons) and [accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) informs an original design; no Apple artwork or interface is copied.

- White canvas #FFFFFF; neutral background #F5F7FA; primary text #152238; secondary #52647A; accent #155BD7; cool border #DCE5F1. Dark documentation and charts may remain dark for readability. No purple gradients.
- 28–32px feature-panel corners, 20px cards, 14px controls; 8px spacing grid. Avoid excessive nested cards.
- Restrained glass for navigation or transient controls, opaque content surfaces behind dense text and graphs. Provide a solid fallback.
- Use an original stroke icon set (24×24, round caps/joins) with explicit labels on consequential actions; reserve “+” for a contextual add operation, never for unexplained navigation.
- 16px default copy, 14px secondary copy, 24–32px section titles; responsive hero 36–64px. Maintain heading levels and wrap at zoom rather than clipping.
- One visible primary action per task; secondary actions use understated outlines or text. Focus rings, pressed/loading/disabled/error and empty states must remain distinct. Never communicate state by color alone.
- Target 44×44px touch hit areas, 4.5:1 normal-text contrast and 3:1 non-text controls, keyboard access, 200% zoom and reduced-motion fallback. Verify contrast in each actual rendered context, including glass.

## Acceptance before any showcase release

- Verify desktop and mobile viewports (1440, 1024, 390, 320 CSS pixels), 200% zoom, keyboard navigation, visible focus, reading order and contrast.
- Record a real screenshot only after the reviewed version renders; otherwise label the visual “Concept illustration” or “Simulated UI”. Never present a mockup as an implemented product.
- Keep source navigation usable without JavaScript, preserve the project's original README and link only verified destinations. No claims about performance, hardware validation or release availability without evidence.
- This branch changes documentation only. Proposed visuals, usability checks and production deployment are separate gates.
