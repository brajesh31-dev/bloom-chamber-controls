# API
Use each custom element inside a form with a name attribute. Its native internal value is submitted via ElementInternals. All user state is local.

- Clover Toggle: checked boolean, submitted string `true` or `false`, native switch.
- Iris Aperture: value 0–100 integer percentage, diameter = 10 + 0.64 × value (SVG user units).
- Seed Sprout Check: checked boolean, submitted string `true` or `false`, native checkbox.

- Tendril Switch, Seed Bookmark, Stamen Confirm: local boolean states. Petal Radio: daisy/poppy/aster native selection. Mosscap Rating: integer 1–5.
- Vine Stepper: bounded integer 0–7. Pollen Hold: real 800ms uninterrupted hold count. Leaf Split Range: JSON lower/upper bounds, never cross.
- Bud Reveal and Folded Leaf Disclosure: actual slotted disclosure, boolean open state; Escape closes and restores focus. Thistle Cancel: pending/canceled. Branch Undo: exact stage ID seed/shoot/leaf.
