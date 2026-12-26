# Bloom Chamber Controls

**A control that grows into its state.** Individual, dependency-free botanical web components. Each leaf, flower, root or seed mechanism performs one useful interaction.

- [Live gallery](https://brajesh31-dev.github.io/bloom-chamber-controls/)
- [Release process](docs/RELEASE.md) · [All 71 installation commands](docs/COMMANDS.md) · [Architecture](docs/ARCHITECTURE.md)
- [Roadmap](docs/ROADMAP.md) · [Installation](docs/INSTALL.md) · [API](docs/API.md) · [Motion](docs/CHOREOGRAPHY.md) · [Accessibility](docs/ACCESSIBILITY.md) · [Testing](docs/TESTING.md)

## Catalog
71 independently reusable controls in the complete source catalog. Release and deployment status are verified separately.

| Interaction family | Examples | Real behavior |
|---|---|---|
| Switches and choices | Clover Toggle, Petal Radio, Seed Capacity | Native state; bounds and capacity |
| Values and geometry | Iris Aperture, Leaf Split Range, Stem Gap | Exact numeric state drives original artwork |
| Navigation and time | Branch Tabs, Root Return, Germination Timer | Actual content, scrolling and monotonic time |
| Local data | Leaf Image Intake, Plot CSV Check, Herbarium Export | Files stay local; validated data and actual downloads |
| Commit/reverse | Record Draft, Uproot Confirm, Final Bloom | Explicit state changes, undo and reset |


| No. | Control | Function |
|---:|---|---|
| 1 | [Clover Toggle](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-clover-toggle) | Four original clover leaflets unfold or fold on an actual native switch. |
| 2 | [Iris Aperture](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-iris-aperture) | Botanical petals respond to a real percentage input with exact aperture diameter. |
| 3 | [Seed Sprout Check](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-seed-sprout-check) | A seed splits, roots extend and leaves emerge on actual native checked state; all reverse. |
| 4 | [Tendril Switch](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-tendril-switch) | A real local switch coils a living vine around a trellis and reverses into its loose tendril. |
| 5 | [Petal Radio](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-petal-radio) | Actual native choices unfold one of three original blossoms while the others close. |
| 6 | [Mosscap Rating](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-mosscap-rating) | Original mushroom caps grow to reflect a real native one-to-five rating. |
| 7 | [Vine Stepper](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-vine-stepper) | A real bounded step count extends a vine through leaf nodes. |
| 8 | [Pollen Hold](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-pollen-hold) | Pollen grains gather only after a genuine 800 ms hold; release triggers the local action. |
| 9 | [Leaf Split Range](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-leaf-split-range) | Two native range handles constrain real leaf coverage without crossing. |
| 10 | [Bud Reveal](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-bud-reveal) | A flower bud opens to reveal actual supplied disclosure content, then closes on reversal. |
| 11 | [Folded Leaf Disclosure](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-folded-leaf-disclosure) | Native details exposes supplied content as a leaf physically unfolds. |
| 12 | [Seed Bookmark](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-seed-bookmark) | A real local bookmark state docks the original seed into a paper packet. |
| 13 | [Stamen Confirm](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-stamen-confirm) | Original flower stamens contract into a checked center on actual local confirmation and reverse on revoke. |
| 14 | [Thistle Cancel](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-thistle-cancel) | A living thistle bends away on actual cancellation, then returns on restoration. |
| 15 | [Branch Undo](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-branch-undo) | A branch retracts or extends precisely with actual local stage-history undo and redo. |
| 16 | [Sap Progress](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-sap-progress) | Sap fills an original stem according to actual supplied progress, with native progress semantics. |
| 17 | [Pod Counter](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-pod-counter) | Real bounded seed count fills individual wells inside a botanical pod. |
| 18 | [Fern Segments](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-fern-segments) | Native segmented orientation rotates an original fern left, center or right. |
| 19 | [Water Drop Slider](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-water-drop-slider) | Actual numeric volume preference controls the filled droplet, not a sensor. |
| 20 | [Sunflower Compass](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-sunflower-compass) | Sunflower pointer rotates to actual cardinal directions with native radio selection. |
| 21 | [Leaf Anchor](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-leaf-anchor) | A leaf travels to one of nine real anchor positions. |
| 22 | [Moss Selection](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-moss-selection) | Distinct moss plots grow with independent actual checkbox selections. |
| 23 | [Orchid Choice](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-orchid-choice) | An original orchid changes petal color with genuine native variety selection. |
| 24 | [Pollen Color](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-pollen-color) | Original magnified pollen grains reflect the exact native hex color value. |
| 25 | [Petal Opacity](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-petal-opacity) | Original petals reveal a real checkerboard at the exact selected opacity. |
| 26 | [Stem Height](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-stem-height) | A stem scales to the actual selected local centimeter value. |
| 27 | [Canopy Spread](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-canopy-spread) | An original leaf canopy expands to the actual chosen horizontal percentage. |
| 28 | [Root Depth](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-root-depth) | Original branching roots extend to the actual selected local centimeter value. |
| 29 | [Vine Angle](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-vine-angle) | A vine hinges in both directions according to a real signed native angle. |
| 30 | [Leaf Contrast](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-leaf-contrast) | Actual selected foreground and background colors compute WCAG relative luminance contrast. |
| 31 | [Flower Focus](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-flower-focus) | A real native focal-plane choice controls blur across individual original flowers. |
| 32 | [Dew Point Input](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-dew-point-input) | Real temperature and humidity fields calculate approximate dew point; a leaf droplet responds to the input. |
| 33 | [Seed Quantity](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-seed-quantity) | An editable bounded quantity fills individual seed tray cells. |
| 34 | [Stem Gap](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-stem-gap) | Controls the actual CSS pixel gap between three botanical specimens. |
| 35 | [Leaf Alignment](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-leaf-alignment) | Native radio options set actual alignment of a slotted herbarium label. |
| 36 | [Branch Tabs](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-branch-tabs) | Accessible tabs swap real slotted panels while the branch marker moves. |
| 37 | [Vine Breadcrumb](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-vine-breadcrumb) | Navigate a local specimen ancestry path; the vine retracts and grows with actual depth. |
| 38 | [Bud Menu](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-bud-menu) | A folding bud discloses real selectable local actions, with Escape to close. |
| 39 | [Seed Search](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-seed-search) | Filters an actual supplied list of seed names, with visible match counts. |
| 40 | [Petal Page](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-petal-page) | Bounded pagination changes the displayed records and the active petal. |
| 41 | [Root Return](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-root-return) | Returns a real contained scroll region to its top, with its current offset. |
| 42 | [Leaf Filter](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-leaf-filter) | Filters actual specimen records by native category selection. |
| 43 | [Germination Timer](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-germination-timer) | A real local countdown grows the shoot, with pause and restart. |
| 44 | [Bloom Stopwatch](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-stopwatch) | Monotonic elapsed time turns a flower hand and supports pause and reset. |
| 45 | [Daylength Dial](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-daylength-dial) | Select the real daylight duration and complementary darkness in a 24-hour cycle. |
| 46 | [Sowing Date](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-sowing-date) | Native calendar input updates a specimen seed label and real weekday. |
| 47 | [Watering Interval](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-watering-interval) | Compute a real next calendar date from a supplied date and interval. |
| 48 | [Growth Stage](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-growth-stage) | Native lifecycle selection reveals actual plant anatomy in either direction. |
| 49 | [Leaf Compare](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-leaf-compare) | Native range clips the actual fresh and dried botanical illustrations. |
| 50 | [Bloom Caption](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-caption) | Edit a real specimen caption with a plain-text preview and length limit. |
| 51 | [Root Text Count](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-root-text-count) | Counts actual Unicode code points and whitespace-delimited words in editable text. |
| 52 | [Seed Name](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-seed-name) | Edits and validates a nonblank native form label with a real packet preview. |
| 53 | [Herbarium Tag](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-herbarium-tag) | Adds or removes normalized unique tags with actual submitted JSON. |
| 54 | [Local File Petal](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-local-file-petal) | Select or clear a real local file with its name, byte size and native File form value. |
| 55 | [Leaf Image Intake](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-leaf-image-intake) | Decode and preview a bounded local raster file without uploading it. |
| 56 | [Garden Text Import](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-garden-text-import) | Read an actual local UTF-8 text file into editable form state. |
| 57 | [Seed JSON Check](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-seed-json-check) | Validate a real local JSON array with unique seed names and positive integral quantities. |
| 58 | [Plot CSV Check](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-plot-csv-check) | Parse quoted local CSV and validate unique plot records with quantities. |
| 59 | [Herbarium Export](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-herbarium-export) | Exports actual local record JSON or formula-safe CSV with a Blob download. |
| 60 | [Stem Reorder](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-stem-reorder) | Real reorder of specimen names with buttons or drag, using actual submitted order. |
| 61 | [Branch Swap](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-branch-swap) | Two specimen branches trade their actual positions and reverse exactly. |
| 62 | [Pot Allocation](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-pot-allocation) | Move real seed units between two pots without changing the conserved total. |
| 63 | [Seed Capacity](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-seed-capacity) | Native seed tray cells enforce a real six-unit capacity with reversible placement. |
| 64 | [New Label](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-new-label) | Draft label changes only become the submitted label when applied. |
| 65 | [Uproot Confirm](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-uproot-confirm) | Explicit reversible confirmation removes a local specimen only after review. |
| 66 | [Root Restore](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-root-restore) | Restore individual archived local records and undo the last restoration. |
| 67 | [Record Draft](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-record-draft) | Two real draft fields save atomically or discard to the committed record. |
| 68 | [Seed Sort](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-seed-sort) | Sort actual seed records by name or quantity, preserving ties and original order. |
| 69 | [Bloom Checklist](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-checklist) | Native prerequisite-aware checklist retracts dependent steps on uncheck. |
| 70 | [Review Bloom](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-review) | Reviews an actual specimen and quantity snapshot; edits invalidate review. |
| 71 | [Final Bloom](https://brajesh31-dev.github.io/bloom-chamber-controls/demo.html?control=bloom-final) | Distinct review and confirm stages bloom a real local choice; edits or undo revoke confirmation. |

## Use in any website

Each control is a single JavaScript file with embedded original visual art and styles. Form-associated controls expose native browser form values, keyboard interaction and reset.

### Direct source (no bundler)

```html
<script type="module" src="./bloom-clover-toggle.js"></script>
<form>
  <bloom-clover-toggle name="enabled"></bloom-clover-toggle>
  <button type="reset">Reset</button>
</form>
```

### Individual and umbrella packages

Use GitHub Packages with the configured scoped registry. Once the registry release is verified, install just one control or the whole kit:

```sh
npm install @brajesh31-dev/bloom-clover-toggle
npm install @brajesh31-dev/bloom-chamber-controls
```

```js
import '@brajesh31-dev/bloom-clover-toggle';
// Or import '@brajesh31-dev/bloom-chamber-controls/bloom-clover-toggle';
```

See the [complete command table](docs/COMMANDS.md) and [installation guide](docs/INSTALL.md). Public npmjs is not enabled by this release.

## Development

Run the local source check and the six browser test configurations. Deploy via GitHub Actions, publish archives and GitHub Packages after verification. MIT · Brajesh Kumar.
