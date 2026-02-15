# AstraZeneca Brand Guide (Extracted)

## Colors

### Primary Palette

| Role | Hex | RGB | Usage |
|------|-----|-----|-------|
| Body text | `#3C4242` | rgb(60, 66, 66) | Default text color across all pages |
| AZ Maroon | `#830051` | rgb(131, 0, 81) | Primary brand accent; category labels, hover states |
| AZ Magenta | `#D0006F` | rgb(208, 0, 111) | CTA arrows, active link highlights |
| AZ Pink | `#D9338C` | rgb(217, 51, 140) | Secondary accent; tag text, decorative elements |
| Navy Blue | `#003865` | rgb(0, 56, 101) | Occasional section backgrounds |
| Black | `#000000` | rgb(0, 0, 0) | Hero text overlays, some headings |
| White | `#FFFFFF` | rgb(255, 255, 255) | Page background, text on dark sections |

### Neutral Palette

| Role | Hex | RGB | Usage |
|------|-----|-----|-------|
| Dark gray | `#1B1B1B` | rgb(27, 27, 27) | Footer background |
| Mid dark gray | `#3C4242` | rgb(60, 66, 66) | Body text, CTA borders |
| Subtle text | `#4F5757` | rgb(79, 87, 87) | Secondary/muted text |
| Disabled | `#808080` | rgb(128, 128, 128) | Disabled states |
| Light border | `#D2D2D2` | rgb(210, 210, 210) | Subtle borders, footer text |
| Section bg | `#F8F8F8` | rgb(248, 248, 248) | Alternating section backgrounds |
| Light bg | `#F4F4F4` | - | Alternate light backgrounds |

## Typography

### Font Families

| Role | Stack | Notes |
|------|-------|-------|
| **Headings** | `lexia, Times, "Times New Roman", serif` | Custom serif font "Lexia"; loaded as web font. Distinctive brand identity. |
| **Body** | `"Helvetica Neue", Helvetica, Arial, sans-serif` | Standard sans-serif stack |
| **Thin display** | `LexiaThin` | Used for large display text in heroes |

### Heading Styles

| Element | Size | Weight | Line-height | Color |
|---------|------|--------|-------------|-------|
| h1 | 42px | 300 (light) | 48px | `#000000` |
| h2 | 23px | 400 (regular) | 30px | `#3C4242` |
| h3 | 23px | 400 (regular) | 30px | varies (often white on dark bg) |
| h4 | 16px | 700 (bold) | 20px | `#000000` |

### Body Text

| Property | Value |
|----------|-------|
| Font size | 16px |
| Line height | 20px |
| Color | `#3C4242` |

## Buttons / CTAs

AstraZeneca uses **ghost/outline buttons** as the primary CTA style:

| Property | Value |
|----------|-------|
| Background | transparent |
| Border | 1px solid `#3C4242` |
| Text color | `#3C4242` |
| Font | lexia (serif) |
| Font size | 16px |
| Padding | 15px 45px 15px 15px |
| Border radius | 2px |
| Arrow | Right-pointing arrow icon after text (magenta `#D0006F`) |

On dark backgrounds, CTAs invert to white border + white text.

## Logo

| Asset | Path |
|-------|------|
| Color logo | `/etc/designs/az/images/logo-az.png` |
| White logo | `/etc/designs/az/images/logo-az-white.png` |
| Condensed color | `/etc/designs/az/images/logo-az-condensed.png` |
| Condensed white | `/etc/designs/az/images/logo-az-condensed-white.png` |
| Favicon | `/etc/designs/az/images/favicons/icon-favicon.ico` |
| Apple touch | `/etc/designs/az/images/favicons/icon-apple-touch-icon.png` |

## Layout Patterns

- **Max content width**: ~1200px centered
- **Section padding**: Generous vertical padding (60-80px typical)
- **Grid**: Typically 2-3 column layouts on desktop, single column mobile
- **Footer**: Dark background (`#1B1B1B`), 3-column layout with logo bottom-left

## Cookie Consent

- Uses "Privacy Preferences" banner (Tealium/CookieReports based)
- Buttons: "Accept", "Reject All Cookies", "Save Preferences"
- Selector to try: look for buttons containing "Accept" text or `#onetrust-accept-btn-handler`
- The banner appears on first visit; cookies persist after dismissal

## Additional Notes

- The site is built on Adobe Experience Manager (AEM 6.x)
- CSS is served from `/etc/designs/az/css/base.min.css` (CloudFront-protected)
- Custom web font "az-webfont" attempted but 404s on many requests (woff2, woff, ttf, eot)
- Lexia font loads successfully as the primary brand typeface
- Dark site check endpoint exists at `/content/astraz/jcr:content.darkSite.json`
