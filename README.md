# Travel-Agency
makes plan for your next best budget trip.
# Changes are made in the initial index HTML and CSS files Listed below

### HTML Changes

- **Rebranding & Navigation (`<header>`, `<title>`, `<footer>`)**
  - Updated brand identity from *Vista Travels* to **Vista EcoTrails (`Earth First`)** focused on global eco-treks, mountains, and greenery.
  - Added `#scrollProgress` indicator bar and added `#expenditure` to `.nav-links`.
  - Updated footer details to the Kathgodam–Haldwani Eco Hub.
- **Hero Section (`#home`)**
  - Added `<canvas id="heroParticles" class="hero-particles-canvas">` for the interactive night-stargazing sky and cursor star-trail.
  - Added full-width 3-layer `<svg class="hero-mountains">` green triangular mountain ridges spanning edge-to-edge.
  - Added `hero-glass-pill` badges (`🌿 Sustainable Global Mountain & Forest Expeditions`, `🏔️ 37 Curated Eco-Treks`, `🧭 Haldwani Basecamp Routing`, `🌱 Leave-No-Trace Certified`).
  - Updated `#heroStartBtn` (`Start Planning Your Trip`) with `.btn-magnetic` and an inline trailing SVG arrow.
- **Budget Planning Assistant (`#budget-planner`)**
  - Moved `₹5,000` (`.min-budget`) and `₹5,00,000` (`.max-budget`) to the start and end of `#budgetRange` inside `.slider-limit-row`, with live `#currentBudgetDisplay` (`step="5000"` + mouse-wheel support).
  - Replaced `<input type="number" id="travelersCount">` with custom origin-aware tabular selector `#travelersPicker` (`#travelersTrigger`, `#travelersMenu`, `#travelersTable` for `1–20`).
  - Replaced `<select id="tripDuration">` with matching origin-aware tabular selector `#durationPicker` (`#durationTrigger`, `#durationMenu`, `#durationTable`).
  - Updated `#findPackagesBtn` (`Find Packages Within Budget`) with `.btn-magnetic` and a trailing SVG arrow.
  - Added `#packageCountBadge` to `#recommendedPackages`, keeping `#packageDisplayArea` empty prior to search.
- **Route Planning & Visualization (`#routes`)**
  - Removed the `.section-subtitle` (`"Plan your journey across India with interactive route mapping"`).
  - Pre-populated `#startDestination` with `Haldwani, Uttarakhand` and linked `#endDestination`, `#routeMode`, `#toggleMapBtn`, and magnetic `#generateRouteBtn` (`Generate Route Plan` + trailing arrow).
  - Updated `#routeDetails` to host the animated mercury route bar and milestone celebration.
- **Expenditure Tracker (`#expenditure`)**
  - Added `#expenditureBarSubtitle` and `#expenditureMercuryWrap` inside `.breakdown-section` to display the checkpoint mercury bar with per-leg costs in `₹`.
- **Removed Bottom Section**
  - Completely removed `<section class="section" id="destinations">` (*Stops, Resorts & Destinations*).
- **Embedded Application Logic (`<script>`)**
  - Replaced `<script src="app.js"></script>` with self-contained inline JavaScript:
    - `DESTINATIONS`: Researched dataset of all **37 treks/destinations** with Haldwani distances, trek km, intermediate city stops, per-person base rates, leg-by-leg costs, Unsplash photo URLs, and `makeScenicFallbackSvg()` offline fallbacks.
    - `initHeroParticles()`: Twinkling night stars + 4-point star cursor trail (`drawFourPointStar`) that pauses when hovering `.hero-glass-pill`.
    - `initMagneticButtons()` & `smoothScrollToSection()`: Cursor-leaning buttons and viewport-fitted section scrolling.
    - `initBudgetSlider()` & `initTabularMenus()`: Live `₹` slider + wheel scroll and 1–20 / duration origin-aware tables.
    - `renderSuggestedPackages()`: 5-card skeleton shimmer handoff, max-5 budget filtering, rounded square-thumbnail cards, and `.liquid-selected` liquid-glass selection transition.
    - `drawTravelMap()`: High-DPI canvas map with eco-topographic contours, glowing blue route path from Haldwani, city pins, and a destination distance callout box with pointer arrow.
    - `renderMercuryRoutePlan()`: Sequential blue mercury fill with `9%`–`91%` inset checkpoints, two-line segment distance tags, `triggerConfettiBurst()`, and overlaid `.congrats-bubble`.
    - `updateExpenditureSection()`: Summary cards, leg-cost mercury bar, itemized breakdown table, and `#progressDisplay` with `.saved-pointer-anchor` showing saved percentage at the exact end of the progress bar.
    - `populateStaticData()`: Populates Eco-Trek Experts (`#agentDisplayArea`) and Eco-Expedition Fleet (`#economy-cars-list`, `#suv-cars-list`, `#luxury-cars-list`).

---

### CSS Changes (`styles.css`)

- **Eco-Alpine & Night-Sky Color System (`:root`)**
  - Replaced blue/orange theme variables (`#037a9c`, `#ff6b35`) with forest/sage variables (`--forest-deep: #0f291e`, `--primary-color: #1b4332`, `--primary-mid: #2d6a4f`, `--secondary-color: #40916c`, `--accent-color: #52b788`, `--sage-mist: #d8f3dc`, `--sage-soft: #eef7f0`) while keeping `--route-blue: #0ea5e9` for route visualizations.
- **Navbar & Scroll Indicator (`.navbar`, `.scroll-progress`)**
  - Switched `.navbar` to frosted translucent forest glass (`backdrop-filter: blur(12px)`) and styled `.scroll-progress` with an emerald-to-blue gradient.
- **Hero Stargazing Panel & Liquid Glass Pills (`.hero`, `.hero-mountains`, `.hero-glass-pill`)**
  - Replaced the orange-blue gradient and `@keyframes patternMove` moving SVG triangle with a deep night-blue sky gradient (`#030712` → `#102e47`), layered full-width green mountains (`.hero-mountains`), and `.hero-particles-canvas`.
  - Added `.hero-glass-pill` hover-only liquid-glass lift, `backdrop-filter: blur(18px) saturate(180%)`, and diagonal light-sweep animation (`@keyframes liquidGlassSweep`).
- **Magnetic Buttons (`.btn-primary`, `.btn-hero`, `.btn-arrow`)**
  - Styled pill buttons with smooth magnetic transform transitions and `.btn-arrow` hover translation.
- **Budget Controls & Origin-Aware Tabular Menus (`.slider-limit-row`, `.custom-picker`, `.origin-table-menu`, `.tabular-grid`, `.duration-table`)**
  - Aligned `.min-budget` and `.max-budget` inline on both ends of `.slider` with dynamic track-fill styling.
  - Added `.origin-table-menu` (with `.flip-up` origin awareness) and compact `5×4` `.tabular-grid` / `.table-cell-btn` styles for `1–20` travelers without scrollbars.
- **Skeleton Shimmer & Liquid Glass Package Cards (`.skeleton-card`, `.shimmer`, `.package-card`, `.package-thumb`, `.liquid-selected`)**
  - Added `@keyframes skeletonShimmer` loading placeholders.
  - Styled `.package-card` with front rounded square `.package-thumb`, uppercase `.package-title`, `.package-region`, muted `.package-distance-sub`, and `.package-price-pill`.
  - Added `.package-card.liquid-selected` with `@keyframes liquidGlassPop` and `@keyframes liquidGlassSweep`.
- **Mercury Route Bar, Un-cropped Inset & Overlaid Celebration (`.mercury-timeline-wrap`, `.mercury-line-bg`, `.mercury-node`, `.mercury-segment-tag`, `.congrats-bubble`, `.confetti-piece`)**
  - Set `overflow: visible` on `.itinerary-display`, `.breakdown-section`, `.expenditure-mercury-wrap`, and `.mercury-timeline-wrap` (removing horizontal scrollbars).
  - Inset `.mercury-line-bg` (`left: 9%; right: 9%;`) and enabled `.mercury-city-label` wrapping (`max-width: 120px`) so start/end checkpoints never crop.
  - Added blue mercury fill (`#0ea5e9` → `#2563eb`), dot pop scaling, two-line `.mercury-segment-tag`, `@keyframes confettiFly`, and overlaid `.congrats-bubble` pointer card.
- **Saved Budget Pointer Callout (`.progress-visualization`, `.progress-bar-wrap`, `.saved-pointer-anchor`, `.saved-pointer-arrow`, `.saved-callout-bubble`)**
  - Added relative wrapper `.progress-bar-wrap` and anchored `.saved-pointer-anchor` + upward `.saved-pointer-arrow` + `.saved-callout-bubble` beneath `.progress-bar-container` above `.progress-bar-text`.
- **Layout & Section Cleanup**
  - Switched `.budget-container`, `.vehicle-categories`, and `.expenditure-dashboard` to responsive CSS Grid layouts.
  - Removed all `#destinations` / `.destinations-grid` / `.regional-filters` CSS rules.
