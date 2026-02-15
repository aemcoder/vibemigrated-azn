# AstraZeneca Page Patterns & Block Inventory

## Page Templates

### 1. Landing/Hub Page
**Examples:** homepage (`index`), `our-therapy-areas`, `r-d`, `sustainability`, `partnering`, `media-centre`, `investor-relations`

**Structure:**
- Full-width hero banner with background image, heading in Lexia serif, and CTA button
- Breadcrumb bar below hero
- Intro section with heading + body text
- Card grid sections (2-3 columns)
- Quote/blockquote section
- Stats/counter section
- Feature highlight cards with overlaid text on images
- "You may also like" related content section
- Footer

**Distinguishing features:** Heavy use of full-bleed imagery, multiple CTA cards, stats counters, rich media sections.

### 2. Section Landing Page
**Examples:** `our-therapy-areas--oncology`, `sustainability--climate-change`, `r-d--our-approach`, `careers--great-place-to-work`

**Structure:**
- Full-width hero banner (narrower than hub page)
- Breadcrumb + side navigation (anchor links to sections)
- Intro text section
- Multiple content sections with heading + body + optional image
- Card grid (2-4 columns) linking to sub-pages
- Tabbed content (e.g., disease area tabs)
- Feature cards with image + text overlay
- Related articles carousel or grid
- "You may also like" section
- Footer

**Distinguishing features:** Side navigation (table of contents), more text-heavy than hub pages, section dividers.

### 3. Article/Story Page
**Examples:** `what-science-can-do--topics--disease-understanding--ebv-genomics-chronic-disease-variants-study`, media centre articles

**Structure:**
- Full-width hero with title overlay
- Author/contributor bar with headshots
- Long-form body text with inline images
- Subheadings (h2, h3) breaking up content
- Pull quotes
- "Topics" tag links
- "Related stories" section
- Newsletter signup banner
- "You may also like" cards
- Footer

**Distinguishing features:** Long-form narrative, bylines, topic tags, minimal card grids.

### 4. Listing Page
**Examples:** `media-centre--press-releases`, `media-centre--articles`, `publication`, `what-science-can-do--stories-of-impact`

**Structure:**
- Hero banner
- Filter bar (category, date, topic filters)
- Card grid with pagination
- Each card: thumbnail, date, title, excerpt
- Footer

**Distinguishing features:** Filter controls, repeating card pattern, pagination.

### 5. Location Page
**Examples:** `our-company--our-locations--cambridge`, `our-company--our-locations--gothenburg`, `our-company--our-locations--gaithersburg`

**Structure:**
- Hero banner with location name
- Intro paragraph
- Quote/testimonial with headshot
- "Science in Pictures" image gallery
- Content sections with heading + text
- 3-column info cards (e.g., Collaboration, Community, Culture)
- Quote carousel
- Sustainability section
- "Join AstraZeneca / Partnering" dual CTA cards
- Footer

**Distinguishing features:** Quote carousels, gallery sections, dual CTA cards at bottom.

### 6. People/Leadership Page
**Examples:** `our-company--leadership`, `our-company--our-people`

**Structure:**
- Hero banner
- Grid of people cards (headshot + name + title)
- Bio expandable sections
- Footer

**Distinguishing features:** People card grid with headshots.

### 7. Investor Relations Page
**Examples:** `investor-relations`, `investor-relations--results-and-presentations`

**Structure:**
- Hero banner with CTAs
- Quick links bar (Key facts, Epidemiology, Contacts, etc.)
- Image card grid (reports, events)
- Share price widget (London/Stockholm/NYSE tabs)
- Upcoming events list with dates
- Annual Reports tabs (2024, 2023, etc.)
- 4-column icon cards (Contacts, Shareholder info, FAQs, Governance)
- Footer

**Distinguishing features:** Stock price widget, event calendar, tabbed annual reports.

---

## Block Inventory

### Hero Banner (`hero-banner`)
- Full-width background image
- Overlay text: heading (Lexia serif), optional subheading, CTA button
- Variants: tall (hub pages), short (section pages), with/without dark overlay gradient
- **Pages:** Every page has one

### Breadcrumb (`breadcrumb`)
- Shows page hierarchy: Home > Section > Page
- Light gray background bar
- **Pages:** All pages except homepage

### Side Navigation / Anchor Nav (`anchor-nav`)
- Left sidebar with jump links to page sections
- Sticky on scroll
- **Pages:** Section landing pages (r-d--our-approach, our-therapy-areas--oncology)

### Card Grid (`cards`)
- 2, 3, or 4 column layouts
- Variants:
  - **Image card**: background image with text overlay at bottom
  - **Text card**: white bg, heading + description + CTA link
  - **Icon card**: centered icon, heading, description, CTA (investor relations)
  - **People card**: headshot, name, title
- **Pages:** Nearly all pages

### Feature Card / Promo Card (`feature-card`)
- Large image with text overlay
- Heading + brief text + CTA
- Often full-width or half-width
- Maroon/magenta accent on CTA arrow
- **Pages:** Hub pages, section pages

### Quote / Blockquote (`quote`)
- Large italic serif text
- Attribution line: name, title
- Optional circular headshot
- Sometimes on colored/dark background
- **Pages:** Homepage, location pages, section pages

### Stats Counter (`stats`)
- Large number (animated count-up)
- Label text below
- Typically in a row of 2-4
- **Pages:** Homepage (197 projects), our-therapy-areas, investor-relations

### Tabbed Content (`tabs`)
- Horizontal tab bar
- Content panel changes on tab click
- Used for: disease areas carousel, annual reports, stock prices
- **Pages:** our-therapy-areas--oncology, investor-relations

### Carousel / Slider (`carousel`)
- Horizontal scrolling cards with prev/next arrows
- Disease area cards, news articles
- **Pages:** our-therapy-areas--oncology (disease areas)

### Video Embed (`video`)
- Thumbnail with play button overlay
- Opens modal or inline player (Brightcove)
- **Pages:** Homepage, various content pages

### Article Card Grid (`article-list`)
- Date + title + excerpt cards
- 3-column grid
- Category label on each card
- "CORPORATE PRESS RELEASE" tag style
- **Pages:** Listing pages, homepage "Latest articles"

### Newsletter Signup (`newsletter`)
- Horizontal bar
- Input field + "Sign up" button (magenta)
- **Pages:** Article pages

### Related Content / "You May Also Like" (`related-content`)
- 3-column card row at page bottom
- Image + title cards linking to related pages
- **Pages:** Most pages

### Dual CTA Banner (`dual-cta`)
- Two side-by-side cards with background images
- Heading + description + CTA in each
- Magenta/maroon accent
- **Pages:** Location pages, section pages

### Share Price Widget (`share-price`)
- Tabs: London, Stockholm, NYSE
- Current price, change %, high/low
- Links to share calculator and chart
- **Pages:** investor-relations

### Events List (`events-list`)
- Date (day + month) on left
- Event title + location on right
- Vertical list
- **Pages:** investor-relations

### Filter Bar (`filter-bar`)
- Horizontal filter controls (dropdowns, checkboxes)
- Above listing grids
- **Pages:** Listing pages (articles, press releases, publications)

### Image Gallery (`gallery`)
- Grid of images, possibly lightbox on click
- "Science in Pictures" section
- **Pages:** Location pages

### Column Text (`columns`)
- 2 or 3 column text layout
- Heading + paragraph per column
- **Pages:** Careers (values), location pages

### Full-Width CTA Banner (`cta-banner`)
- Background image or color
- Heading + text + CTA
- Often maroon/dark background
- **Pages:** Section pages bottom area

### People Grid (`people-grid`)
- Grid of circular or square headshots
- Name + title below
- Click for bio expansion
- **Pages:** Leadership, people pages

### Accordion (`accordion`)
- Expandable/collapsible sections
- Heading + expand icon
- **Pages:** FAQ pages, some section pages

---

## Cookie Banner Notes

The cookie consent banner ("Privacy Preferences") appears at the top of every page on first visit. It uses Tealium consent management. Buttons:
- "Accept All"
- "Decline All Optional"
- "Select Preferences+"

The banner uses a dark gray background (`#1B1B1B`) with white text. It pushes content down (not an overlay). After dismissal, a cookie is set and the banner does not reappear.

**Dismiss strategy for screenshots:** Click "Accept All" button on first page visit. The cookie persists for subsequent pages in the same browser context.
