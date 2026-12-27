# SvgPivotStyleBerth

[配布ZIPをダウンロード](./SvgPivotStyleBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


An offline, reversible compatibility conversion for a narrow class of existing decorative SVGs. Some legacy readers ignore CSS transform origin/reference-box declarations. Given an explicitly authored fill-box origin and a static 2-D transform list, this utility computes the equivalent six-value SVG transform attribute without rewriting geometry, colors, IDs, paint order, comments or other bytes.

In a one-time synthetic preflight, Qt SVG 5.15.15 ignored the CSS rotation of a 30 × 10 rectangle: occupied bounds were (10,20)–(40,30), while an independently constructed ordinary rectangle representing the specified 90° rotation around the fill-box center occupied (20,10)–(30,40). Both had 300 colored pixels. This is a concrete reader/version observation, not an allegation that valid CSS is broken in every reader. Our target is the author's explicitly selected CSS meaning, not the legacy reader's unrotated appearance.

## Quick use

Python 3.10+ standard library; no network, accounts, API keys, paid software or additional packages for conversion. Files remain local. Use a fresh output path.

~~~
python3 -B svg_pivot_style_berth.py normalize examples/verification/case-00-source.svg fixed.svg receipt.json --accept-css-fill-box
python3 -B svg_pivot_style_berth.py restore fixed.svg receipt.json original.svg
~~~

The first example retains the authored geometry, changing only its style attribute to transform="matrix(0 1 -1 0 50 0)". The source and independent reference are included. The receipt contains exact old/new lexical spans, document SHA-256, viewport and shape count. Restore checks the candidate hash, reverses spans, checks the original hash and normalizes again, demanding complete receipt equality. It is a byte-restoration record, not an authentication signature. Keep it with the unchanged candidate; editing the candidate deliberately makes restoration HOLD. Neither command overwrites existing destination files. Exit 0 is PASS/RESTORED; 2 is HOLD or an I/O/argument error. PASS is a mathematical guard for the supported profile, not a promise of native rendering every input.

## Supported profile

- Standalone UTF-8 XML 1.0 SVG, default SVG namespace, fixed integer width/height 1–4096 and area ≤4,000,000, optional matching "0 0 W H" viewBox, optional version 1.1 or 2.0. No parent HTML, embedded CSS or viewBox remapping.
- Root direct children only: rect with explicit x/y/width/height (no rounded corners), ellipse with explicit cx/cy/rx/ry, or circle with explicit cx/cy/r. Positive extents. Numeric geometry within ±4096, denominator a power of two ≤16. Solid six-hex-digit RGB fill, optional unique simple ASCII ID and dyadic opacity/fill-opacity in [0,1].
- Each transformed shape has one inline style with exactly three declarations: transform-box:fill-box, transform-origin: A% B%, and transform. Their order may differ. Percentages are within ±200%, fractional ratios dyadic with denominator ≤16 (e.g. 6.25%, 37.5%, -25%). A percentage origin is relative to the untransformed object's fill bounding box, including its x/y offset.
- One to four space-separated functions: rotate(0/±90/±180/±270/±360deg), scale(sx,sy) with two nonzero dyadic factors within ±4, translate(dx,dy) with explicit comma-separated literal px (±4096) or permitted percentage values. Mixed px/% is permitted. Reflection and noncommuting order are supported. No skew, arbitrary-angle approximation, zero scale, CSS variables, calc, keywords, unknown units or extra declarations. Matrix magnitudes must not exceed 2^24 and denominator ≤2^32; no rounding is used.
- Unstyled shapes are kept byte-identical. Source containing a transform attribute, even on another shape, is out of scope; this avoids CSS/attribute ambiguity. Already normalized output is intended for viewing/restoration, not a second normalization pass.
- Up to 1,000,000 source/candidate bytes, 2,000 direct shapes, 600 ASCII characters per transformed style, and 4,000,000 receipt bytes. Literal ASCII attributes only, no entities/attribute escapes, DTD, processing instructions, CDATA, foreign namespace, unknown elements or attributes. XML comments are retained. No text rendering, strokes, scripts, animation, groups, clip paths, masks, filters, paint servers, external references, stylesheet or cascade resolution, physical/print or industrial use. Out-of-profile input is HOLD without candidate generation.

## Exact method

Let the untransformed fill box be (x,y,w,h). For percentage origin ratios a,b, pivot O = (x+aw,y+bh). Translation percentages use w,h, respectively. Regard points as column vectors; form F1…Fn in the written order (rightmost action first on a point), and compose:

    M = T(O) × F1 × ... × Fn × T(-O)

A 90° rotation in SVG coordinates maps (u,v) to (-v,u), so positive quarter-turns follow the screen's downward-positive y axis. The output numbers map (u,v) to (A*u+C*v+E, B*u+D*v+F), in SVG's [A B C D E F] order. The object box is independent of the transformations because it is the object geometry box. Rational arithmetic preserves noncommuting operations, off-box pivots, non-uniform scaling and reflections. All supported operands are finite dyadic rationals, and bounded results are emitted as exact decimal strings. No trigonometric estimates, browser-specific approximation or sampled fitting. The independent oracle instead applies each primitive directly to points in reverse order and derives a matrix from three unit-basis observations, then also checks four corners, center and two off-shape points. Original and candidate shape attributes and all untouched lexical bytes are independently compared.

## Verified evidence

Run from the extracted package, with a fresh output directory:

~~~
sh tests/verify_release.sh review
~~~

Conversion and oracle use Python stdlib. Native comparison additionally needs a trusted installed Qt5/PyQt5 at /usr/bin/python3, Inkscape and Pillow. Verified versions: Qt 5.15.15, Inkscape 1.4 (e7c3feb100, 2024-10-09). Real native readers receive only normal generated candidates and independently constructed ordinary references; rejected inputs are never supplied to them.

- 1,715 synthetic SVGs, 4,173 shapes, 3,453 converted styles, 8,905 transform functions; 24,171 exact point comparisons. Includes 1,349 negative determinants and 3,249 fractional matrices.
- 649,918 non-target lexical bytes match; 1,110,061 original bytes restore exactly. 46 out-of-profile inputs and 11 damaged receipts HOLD.
- Each of Qt and Inkscape compares 60 candidate/reference pairs (120 renders and 762,248 pixels each), all RGBA bytes equal within the same renderer. 48 pairs have an independently baked rectangle-coordinate reference, including overlapping paint and partial opacity; 12 circle/ellipse pairs have matrices reconstructed by independent basis points. Native examples cover a subset of the mathematical profile; these are not tests of every fractional transform or every SVG renderer. Qt and Inkscape differ in aggregate nontransparent pixel counts (37,644 vs 37,702 over their respective 120 renders), so cross-renderer pixel identity is not asserted.
- The original CSS preflight is a one-time observation. Formal/replay native tests never feed unsupported source paths back to native readers. No modern-browser source rendering comparison, no editor roundtrip or unbounded rendering guarantee. Mathematical equivalence is supported by CSS/SVG standards and the independent oracle.

See docs/SOURCES.md and examples/verification/{oracle,qt,inkscape}.json. All examples are self-created, static and silent; no real artwork, external media or personal data. License MIT.
