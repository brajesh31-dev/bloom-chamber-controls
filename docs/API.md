# API
Use each custom element inside a form with a name attribute. Its native internal value is submitted via ElementInternals. All user state is local.

- Clover Toggle: checked boolean, submitted string `true` or `false`, native switch.
- Iris Aperture: value 0–100 integer percentage, diameter = 10 + 0.64 × value (SVG user units).
- Seed Sprout Check: checked boolean, submitted string `true` or `false`, native checkbox.

- Tendril Switch, Seed Bookmark, Stamen Confirm: local boolean states. Petal Radio: daisy/poppy/aster native selection. Mosscap Rating: integer 1–5.
- Vine Stepper: bounded integer 0–7. Pollen Hold: real 800ms uninterrupted hold count. Leaf Split Range: JSON lower/upper bounds, never cross.
- Bud Reveal and Folded Leaf Disclosure: actual slotted disclosure, boolean open state; Escape closes and restores focus. Thistle Cancel: pending/canceled. Branch Undo: exact stage ID seed/shoot/leaf.

- Sap Progress: supplied integer 0–100; no invented progress. Pod Counter: occupied seed count. Fern Segments: native segment choice. Water Drop Slider: volume preference percent. Sunflower Compass: cardinal orientation and degree getter.
- Leaf Anchor: grid position and coordinates. Moss Selection: JSON independent selection. Orchid Choice: variety ID. Pollen Color: native color hex. Petal Opacity: percent.
- Stem Height and Root Depth: selected centimeters; Canopy Spread: horizontal percent. Vine Angle: signed degrees. Leaf Contrast: JSON foreground and background hex; ratio getter. Flower Focus: near/far native focal plane.
- Dew Point Input: JSON temperature °C and humidity percent; approximate dewPoint getter (Magnus formula, not measurement). Seed Quantity: integer 0–24, direct edit or bounded step. Stem Gap: integer 0–46 CSS px. Leaf Alignment: left/center/right; optional slotted label.
- Branch Tabs: root/stem/flower with corresponding named slots; Arrow keys, Home and End activate panels. Vine Breadcrumb: complete slash-separated local ancestry, depth getter. Bud Menu: Inspect/Label/Archive (caller handles action); Escape closes. Seed Search: string query, records array setter and filtered array getter.
- Petal Page: 1-based page and pages array setter. Root Return: actual contained scroll offset in pixels, optional slot for records. Leaf Filter: all/herb/flower/tree, records setter and filtered getter.
- Germination Timer: integer seconds 1–120 (configured duration), remaining seconds, running getter and bloom-complete event; local countdown. Bloom Stopwatch: elapsed milliseconds, running getter. Daylength Dial: half-hour increments 0–24 and darkness getter. Sowing Date: ISO date or empty string, calculated weekday.
- Watering Interval: JSON date and 1–14 days, nextDate getter (UTC calendar arithmetic). Growth Stage: seed/shoot/leaf/flower. Leaf Compare: 0–100 fresh reveal percent. Bloom Caption: plain-text string up to 80 UTF-16 code units.
- Root Text Count: input text, code-point characters and whitespace-split words getters. Seed Name: text value, normalized and valid getters, nonblank native validity. Herbarium Tag: unique normalized tags (JSON value, tags array getter), eight tags max. Local File Petal: file getter/setter (File or null), name getter and actual file submitted through FormData; no network transfer.
- Leaf Image Intake: local raster File, maximum 5 MiB, decoded preview and dimensions, revokes object URL. Garden Text Import: plain UTF-8 local file up to 64 KiB, text value. Seed JSON Check: array of 1–100 unique name/quantity records, quantity integer 1–10000. Plot CSV Check: header plot,quantity, quoted fields supported, unique plot names and integer quantities; records and error getters. Both validators retain raw text and native form validity; no uploads.
- Herbarium Export: format json/csv, records setter and exact serialize() output; CSV text fields beginning with spreadsheet formula prefixes are apostrophe-protected. Stem Reorder: JSON array with exact ordered permutation; keyboard-accessible native move buttons and native drag. Branch Swap: sage,mint or mint,sage. Pot Allocation: JSON left/right nonnegative integer quantities summing to 12; allocation getter.
- Seed Capacity: JSON sorted unique slot indices 0–7, max six active, cells getter. New Label: committed string and separate draft getter; nonblank apply or discard. Uproot Confirm: present/removed; reviewing getter, explicit confirmation and restore. Root Restore: JSON array of restored names, restored getter, LIFO undo.
