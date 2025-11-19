# News & Updates Management

Guide to managing news items and announcements on the UiASub website.

## Current Implementation

Currently, news items are hardcoded in the HTML files:

- `pages/news.html` (Norwegian)
- `en/pages/news.html` (English)

## Adding News Items

### Manual Method (Current)

1. Open the news page:

   ```bash
   # Norwegian
   open pages/news.html
   
   # English
   open en/pages/news.html
   ```

2. Add your news item HTML:

   ```html
   <article class="news-item">
     <div class="news-image">
       <img src="/images/news/your-image.jpg" alt="News title">
     </div>
     <div class="news-content">
       <time datetime="2025-11-19">19. november 2025</time>
       <h3>Your News Title</h3>
       <p>Brief description of the news item...</p>
       <a href="/pages/news-detail.html" class="read-more">Les mer →</a>
     </div>
   </article>
   ```

3. Add the news image:

   ```bash
   cp your-image.jpg images/news/
   ```

4. Commit and push:

   ```bash
   git add pages/news.html images/news/your-image.jpg
   git commit -m "Add news: Your News Title"
   git push
   ```

## Future Improvement: JSON-Based News

### Recommended Structure

Create a dynamic news system similar to member management:

**1. Create data file** (`data/news.json`):

```json
[
  {
    "id": 1,
    "date": "2025-11-19",
    "title_no": "Vi vant TAC Challenge 2025!",
    "title_en": "We won TAC Challenge 2025!",
    "excerpt_no": "UiASub tok førsteplass i årets TAC Challenge...",
    "excerpt_en": "UiASub took first place in this year's TAC Challenge...",
    "content_no": "Full content in Norwegian...",
    "content_en": "Full content in English...",
    "image": "tac-challenge-2025.jpg",
    "category": "achievement",
    "featured": true
  }
]
```

**2. Create rendering script** (`js/news-render.js`):

```javascript
async function loadNews() {
  try {
    const response = await fetch('/data/news.json')
    const newsItems = await response.json()
    const language = detectLanguage()
    
    const container = document.getElementById('news-container')
    container.innerHTML = newsItems
      .sort((a, b) => new Date(b.date) - new Date(a.date))
      .map(item => renderNewsItem(item, language))
      .join('')
  } catch (error) {
    console.error('Failed to load news:', error)
  }
}

function renderNewsItem(item, language) {
  const title = language === 'en' ? item.title_en : item.title_no
  const excerpt = language === 'en' ? item.excerpt_en : item.excerpt_no
  
  return `
    <article class="news-item" data-id="${item.id}">
      <div class="news-image">
        <img src="/images/news/${item.image}" alt="${title}">
      </div>
      <div class="news-content">
        <time datetime="${item.date}">${formatDate(item.date, language)}</time>
        <h3>${title}</h3>
        <p>${excerpt}</p>
        <a href="/pages/news-detail.html?id=${item.id}" class="read-more">
          ${language === 'en' ? 'Read more' : 'Les mer'} →
        </a>
      </div>
    </article>
  `
}

function formatDate(dateString, language) {
  const date = new Date(dateString)
  return date.toLocaleDateString(language === 'en' ? 'en-US' : 'nb-NO', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
}
```

**3. Update HTML pages**:

```html
<!-- pages/news.html -->
<!DOCTYPE html>
<html lang="no">
<head>
  <!-- ... meta tags ... -->
  <script src="/js/news-render.js"></script>
</head>
<body>
  <div id="header-container"></div>
  
  <main>
    <h1>Nyheter</h1>
    <div id="news-container">
      <!-- News items loaded dynamically -->
      <div class="loading">Laster nyheter...</div>
    </div>
  </main>
  
  <div id="footer-container"></div>
  
  <script>
    loadNews()
  </script>
</body>
</html>
```

### Benefits of JSON-Based News

- ✅ Easier to add/edit news items
- ✅ Automatic sorting by date
- ✅ Better maintainability
- ✅ Reusable across pages (featured news on home page)
- ✅ Can add filtering/search functionality
- ✅ SEO-friendly with proper metadata

## News Categories

Suggested categories for organization:

| Category | Norwegian | English | Description |
|----------|-----------|---------|-------------|
| `achievement` | Prestasjoner | Achievements | Competition wins, awards |
| `event` | Arrangement | Events | Meetings, workshops, demos |
| `announcement` | Kunngjøring | Announcements | General updates |
| `recruitment` | Rekruttering | Recruitment | Open positions |
| `sponsor` | Sponsor | Sponsors | New partnerships |
| `project` | Prosjekt | Projects | ROV updates, tech progress |

## News Detail Pages

### Single Page Approach

Use query parameters to show individual news items:

**URL**: `/pages/news-detail.html?id=1`

**Implementation** (`js/news-detail.js`):

```javascript
async function loadNewsDetail() {
  const params = new URLSearchParams(window.location.search)
  const newsId = parseInt(params.get('id'))
  
  if (!newsId) {
    window.location.href = '/pages/news.html'
    return
  }
  
  try {
    const response = await fetch('/data/news.json')
    const newsItems = await response.json()
    const item = newsItems.find(n => n.id === newsId)
    
    if (!item) {
      show404()
      return
    }
    
    renderNewsDetail(item)
  } catch (error) {
    console.error('Failed to load news detail:', error)
  }
}

function renderNewsDetail(item) {
  const language = detectLanguage()
  const title = language === 'en' ? item.title_en : item.title_no
  const content = language === 'en' ? item.content_en : item.content_no
  
  document.title = `${title} - UiASub`
  document.getElementById('news-detail-container').innerHTML = `
    <article class="news-detail">
      <img src="/images/news/${item.image}" alt="${title}">
      <time datetime="${item.date}">${formatDate(item.date, language)}</time>
      <h1>${title}</h1>
      <div class="news-body">${content}</div>
    </article>
  `
}
```

## SEO Optimization

### Open Graph Tags

Add to news detail pages:

```html
<meta property="og:title" content="News title">
<meta property="og:description" content="News excerpt">
<meta property="og:image" content="https://uiasub.github.io/images/news/image.jpg">
<meta property="og:type" content="article">
<meta property="article:published_time" content="2025-11-19T10:00:00Z">
```

### Structured Data

Add JSON-LD for rich snippets:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "News title",
  "image": "https://uiasub.github.io/images/news/image.jpg",
  "datePublished": "2025-11-19T10:00:00Z",
  "author": {
    "@type": "Organization",
    "name": "UiASub"
  }
}
</script>
```

## Best Practices

### Images

- **Format**: JPG for photos, PNG for graphics
- **Size**: Max 1200px width, compressed
- **Alt text**: Descriptive for accessibility
- **File naming**: `lowercase-with-hyphens-2025-11-19.jpg`

### Writing News

**Structure**:

1. **Headline**: Clear and concise (50-70 characters)
2. **Excerpt**: Brief summary (150-200 characters)
3. **Body**: Full story with paragraphs
4. **Call to action**: Link to more info if applicable

**Style**:

- Use active voice
- Keep paragraphs short (2-4 sentences)
- Include relevant keywords naturally
- Add quotes when featuring people
- Proofread before publishing

### Archiving

For old news items:

- Keep in JSON but add `"archived": true`
- Filter out archived items from main feed
- Create separate archive page if needed

---

[← Project Structure](Project‐Structure) | [Sponsors Management →](Sponsors‐Management)
