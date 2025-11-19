# Sponsors Management

Guide to managing sponsor information and logos on the UiASub website.

## Overview

Sponsors are displayed on the sponsors page with logos, descriptions, and links:

- `pages/sponsors.html` (Norwegian)
- `en/pages/sponsors.html` (English)

## Current Structure

Sponsors are organized in tiers:

### Sponsor Tiers

| Tier | Description | Logo Size | Prominence |
|------|-------------|-----------|------------|
| **Hovedsponsorer** / **Main Sponsors** | Primary partners | Large | Top section |
| **Samarbeidspartnere** / **Partners** | Supporting partners | Medium | Middle section |
| **Støttespillere** / **Supporters** | Contributors | Small | Bottom section |

## Adding a New Sponsor

### 1. Prepare the Logo

**Requirements**:

- **Format**: PNG with transparency, or SVG
- **Size**: At least 400px width for main sponsors
- **Background**: Transparent preferred
- **File naming**: `sponsor-name-logo.png` (lowercase with hyphens)

**Optimization**:

```bash
# Using ImageOptim, TinyPNG, or similar
# Or command line:
pngquant --quality=65-80 sponsor-logo.png -o sponsor-logo-optimized.png
```

### 2. Add Logo to Repository

```bash
# Copy logo to sponsors directory
cp sponsor-logo.png images/sponsors/

# Commit
git add images/sponsors/sponsor-logo.png
git commit -m "Add logo for [Sponsor Name]"
```

### 3. Update HTML Pages

#### Norwegian Version (`pages/sponsors.html`)

```html
<div class="sponsor-card">
  <img src="/images/sponsors/sponsor-logo.png" alt="Sponsor Name logo">
  <h3>Sponsor Name</h3>
  <p>Kort beskrivelse av sponsoren på norsk...</p>
  <a href="https://sponsor-website.com" target="_blank" rel="noopener">
    Besøk nettsiden →
  </a>
</div>
```

#### English Version (`en/pages/sponsors.html`)

```html
<div class="sponsor-card">
  <img src="/images/sponsors/sponsor-logo.png" alt="Sponsor Name logo">
  <h3>Sponsor Name</h3>
  <p>Brief description of the sponsor in English...</p>
  <a href="https://sponsor-website.com" target="_blank" rel="noopener">
    Visit website →
  </a>
</div>
```

### 4. Commit and Deploy

```bash
git add pages/sponsors.html en/pages/sponsors.html
git commit -m "Add new sponsor: [Sponsor Name]"
git push origin main
```

## Sponsor Card Styling

### HTML Structure

```html
<section class="sponsors-tier">
  <h2>Hovedsponsorer</h2>
  <div class="sponsors-grid main-sponsors">
    <div class="sponsor-card">
      <div class="sponsor-logo">
        <img src="/images/sponsors/logo.png" alt="Sponsor name">
      </div>
      <div class="sponsor-info">
        <h3>Sponsor Name</h3>
        <p>Description...</p>
        <a href="https://..." target="_blank" rel="noopener">
          Besøk nettsiden →
        </a>
      </div>
    </div>
  </div>
</section>
```

### CSS Classes

```css
/* Sponsor tiers */
.sponsors-tier {
  margin: var(--spacing-3xl) 0;
}

/* Grid layouts by tier */
.main-sponsors {
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--spacing-xl);
}

.partners {
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: var(--spacing-lg);
}

.supporters {
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: var(--spacing-md);
}

/* Sponsor card */
.sponsor-card {
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  padding: var(--spacing-lg);
  text-align: center;
  box-shadow: var(--shadow-md);
  transition: transform 0.2s, box-shadow 0.2s;
}

.sponsor-card:hover {
  transform: translateY(-5px);
  box-shadow: var(--shadow-lg);
}

/* Logo sizing by tier */
.main-sponsors .sponsor-logo img {
  max-height: 120px;
}

.partners .sponsor-logo img {
  max-height: 80px;
}

.supporters .sponsor-logo img {
  max-height: 60px;
}
```

## Moving Sponsors Between Tiers

When a sponsor's tier changes:

1. **Find the sponsor card** in the HTML
2. **Cut** the entire `<div class="sponsor-card">...</div>` block
3. **Paste** into the appropriate tier section
4. **Update logo size** if CSS is tier-specific
5. **Commit** with clear message:

   ```bash
   git commit -m "Move [Sponsor Name] to [New Tier] tier"
   ```

## Removing a Sponsor

### Option 1: Archive (Recommended)

Keep for historical purposes:

```html
<!-- Archived: 2025-11-19
<div class="sponsor-card">
  <img src="/images/sponsors/old-sponsor.png" alt="Old Sponsor">
  ...
</div>
-->
```

### Option 2: Full Removal

```bash
# Remove from HTML (both languages)
# Then remove logo file
git rm images/sponsors/old-sponsor-logo.png

# Commit
git commit -m "Remove sponsor: [Sponsor Name]"
git push
```

## Future Improvement: JSON-Based Sponsors

### Recommended Structure

Create a dynamic sponsor system:

**1. Create data file** (`data/sponsors.json`):

```json
[
  {
    "id": 1,
    "name": "Sponsor Name",
    "tier": "main",
    "logo": "sponsor-logo.png",
    "description_no": "Beskrivelse på norsk...",
    "description_en": "Description in English...",
    "website": "https://sponsor-website.com",
    "active": true,
    "since": "2023",
    "order": 1
  }
]
```

**2. Create rendering script** (`js/sponsors-render.js`):

```javascript
async function loadSponsors() {
  try {
    const response = await fetch('/data/sponsors.json')
    const sponsors = await response.json()
    const language = detectLanguage()
    
    // Filter active sponsors
    const active = sponsors.filter(s => s.active)
    
    // Group by tier
    const byTier = {
      main: active.filter(s => s.tier === 'main').sort((a, b) => a.order - b.order),
      partner: active.filter(s => s.tier === 'partner').sort((a, b) => a.order - b.order),
      supporter: active.filter(s => s.tier === 'supporter').sort((a, b) => a.order - b.order)
    }
    
    // Render each tier
    renderTier('main-sponsors', byTier.main, language)
    renderTier('partners', byTier.partner, language)
    renderTier('supporters', byTier.supporter, language)
  } catch (error) {
    console.error('Failed to load sponsors:', error)
  }
}

function renderSponsor(sponsor, language) {
  const description = language === 'en' ? sponsor.description_en : sponsor.description_no
  const visitText = language === 'en' ? 'Visit website' : 'Besøk nettsiden'
  
  return `
    <div class="sponsor-card" data-id="${sponsor.id}">
      <div class="sponsor-logo">
        <img src="/images/sponsors/${sponsor.logo}" alt="${sponsor.name} logo">
      </div>
      <div class="sponsor-info">
        <h3>${sponsor.name}</h3>
        <p>${description}</p>
        <a href="${sponsor.website}" target="_blank" rel="noopener">
          ${visitText} →
        </a>
      </div>
    </div>
  `
}
```

### Benefits

- ✅ Easier to add/remove/reorder sponsors
- ✅ Consistent across Norwegian and English
- ✅ Simple tier management
- ✅ Can track sponsor history
- ✅ Enables filtering and search
- ✅ Reusable on other pages (footer sponsor logos)

## Sponsor Page Layout

### Responsive Grid

```css
/* Mobile: Single column */
.sponsors-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--spacing-md);
}

/* Tablet: 2 columns */
@media (min-width: 768px) {
  .sponsors-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop: 3-4 columns depending on tier */
@media (min-width: 1024px) {
  .main-sponsors {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .partners {
    grid-template-columns: repeat(3, 1fr);
  }
  
  .supporters {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

## Logo Guidelines

### Quality Standards

- **Resolution**: At least 2x display size (for retina screens)
- **Format**:
  - SVG preferred (scales perfectly)
  - PNG with transparency second choice
  - Avoid JPG (no transparency, compression artifacts)
- **Color**:
  - Original brand colors
  - Ensure good contrast on white background
  - Provide dark mode version if needed

### Accessibility

```html
<!-- Always include descriptive alt text -->
<img src="sponsor-logo.png" 
     alt="Sponsor Name company logo">

<!-- Not just "logo" or empty -->
```

### Optimization Checklist

Before adding a logo:

- [ ] Correct format (SVG or PNG)
- [ ] Transparent background (if PNG)
- [ ] Optimized file size (< 100KB)
- [ ] Proper dimensions (400-800px width)
- [ ] Tested on white and dark backgrounds
- [ ] Alt text written

## Sponsor Recognition

### Additional Ways to Feature Sponsors

**1. Footer logos**:

```html
<div class="footer-sponsors">
  <p>Supported by:</p>
  <div class="sponsor-logos">
    <a href="sponsor-url"><img src="logo1.png" alt="Sponsor 1"></a>
    <a href="sponsor-url"><img src="logo2.png" alt="Sponsor 2"></a>
  </div>
</div>
```

**2. Home page featured section**:

```html
<section class="home-sponsors">
  <h2>Our Partners</h2>
  <div class="sponsor-carousel">
    <!-- Rotating sponsor logos -->
  </div>
</section>
```

**3. Event pages**:
Mention sponsors in competition or event coverage:

```html
<p>Vi vil takke <strong>Sponsor Name</strong> for deres støtte til dette arrangementet.</p>
```

## Tracking & Analytics

Consider adding analytics to track sponsor link clicks:

```html
<a href="sponsor-url" 
   target="_blank" 
   rel="noopener"
   onclick="trackSponsorClick('sponsor-name')">
  Visit website →
</a>
```

```javascript
function trackSponsorClick(sponsorName) {
  // Example: Google Analytics
  if (typeof gtag !== 'undefined') {
    gtag('event', 'sponsor_click', {
      'sponsor_name': sponsorName
    })
  }
}
```

## Communication with Sponsors

When adding/updating sponsors:

1. **Get approval**: Confirm logo and description with sponsor
2. **Share preview**: Send screenshot before going live
3. **Notify when live**: Email confirmation with link
4. **Annual review**: Check if information is still current

---

[← News & Updates](News‐Updates) | [Back to Home](Home)
