# Kindred Stars — Celtic Twilight design kit v4

This asset pack implements the approved Celtic Twilight visual direction, with original Celtic-inspired landscapes and mature cinematic anime characters. It is for Kindred Stars only. The approved board and the controlling v4 brand guide are in reference/.

## Start here
- **website/**: desktop hero, responsive WebP and mobile artwork; use live HTML headline and CTA over the dark/quiet area. Landscape art can be used for lower sections.
- **brand/**: 1024 px app icon (opaque, no baked-in rounded corners), foreground and white Android layers, background layer, favicon, transparent 512 px logo and cream/dark wordmarks. The icon is a simplified production rendition of the board's two-stars-orbit emblem.
- **app/**: splash, welcome artwork, starfield backdrop. Set the wordmark/tagline in the UI.
- **tiles/**, **banners/**: five matching section families; add visible labels in the interface. The banners are darkened for readability.
- **navigation/**: gold transparent PNG navigation and utility icons, plus active tab appearances for Home, Astrology, Zodiac, Cards and Match. Display at 24 px for navigation; preserve the clear space.
- **marketing/**: feature graphic, social formats, separate Love and Work share backgrounds and store screenshot background. Overlays, actual names, scores, headlines and app screenshots are to be added by the developer or designer.
- **zodiac/**: Western sign-symbol medallions and Chinese animal artwork. Sign symbols are not astronomical constellation maps. A real constellation chart must be generated using verified astronomical data.
- **cardology/**: original suit symbols, card back, blank pip-face template and court artwork. Insert real rank and suit from the app; not tarot.
- **ui/**: badges, person markers, elements, loading frames, score ring, chart and cycle layout templates. Templates are decorative layouts only; calculated values, labels, chart positions and compatibility data must come from the application's validated logic.

The asset_manifest.csv provides pixel dimensions, alpha information and an intended usage. Open preview.html after extracting the whole ZIP to browse individual images. Source artwork was generated with the approved reference, and exports were cropped/resized to the requested handoff sizes. The smaller illustration panels are upscaled from a consistent art sheet; they are suitable for screen UI but are not native-resolution print masters.

Use Cormorant Garamond for headings/wordmark and Manrope for UI. See brand/tokens.css. Keep accessibility, text contrast, alt text, platform mask testing, and safe areas in the implementation. This package contains visual assets, not a functioning application or completed store screenshots. The full cardology deck and data-driven astronomical charts should be rendered from the application's data and the provided templates.

## New in v4
- hero-series/: six original hero scenes (Lovers, Friends, Family, Coworkers, the additional two-men hero and a team bonus). Wide website and square mobile exports. Neutral imagery before explicit relationship selection.
- icons/: detailed section and relationship medallions, theme-aware practical functional icons, source SVGs, astrology symbols and card suits. The 12 Chinese animals live in zodiac/.
- reference/: controlling v4 brand guidelines in PDF and Markdown; approved visual board.
- The v4 package supersedes the prior image pack and separate hero series. Use the v4 guide in preference to older versioned instructions. Open preview.html to browse assets and consult asset_manifest.csv for exact raster sizes.
