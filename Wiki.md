# UiASub Website Wiki

Welcome to the UiASub website documentation. This wiki provides a comprehensive guide to the codebase, development workflows, and content management for the UiASub website.

## Table of Contents

1. [Quick Start](#quick-start)
2. [Project Structure](#project-structure)
3. [Member Data Management](#member-data-management)
4. [Authentication & Internal Tools](#authentication--internal-tools)
5. [Styling & CSS](#styling--css)
6. [JavaScript & Logic](#javascript--logic)
7. [Development Workflow](#development-workflow)
8. [Contributing](#contributing)
9. [Contact](#contact)

---

## Quick Start

1. **Clone the repository:**

    ```sh
    git clone https://github.com/UiASub/uiasub.github.io.git
    cd uiasub.github.io
    ```

2. **Preview locally:**

    - **Simple:** Run a local server (avoids CORS issues with JSON data):

    ```sh
    python3 -m http.server
    # Then visit http://localhost:8000 in your browser
    ```

    - **Recommended:** Download and run [Live Server](https://open-vsx.org/vscode/item?itemName=ritwickdey.LiveServer) from the VS Code marketplace.

## Project Structure

The project is organized into logical directories for assets, styles, scripts, and pages.

### Root Directory
- `index.html`: Main landing page (Norwegian).
- `footer.html` / `header.html`: Shared layout components loaded dynamically.
- `service-worker.js`: Handles PWA caching and offline functionality.
- `manifest.webmanifest`: Web app manifest for PWA installation.
- `robots.txt`: Search engine crawling instructions.
- `wiki.md`: This documentation file.

### Directories

#### `pages/` (Norwegian Content)
Contains the main content pages for the Norwegian version of the site.
- `about.html`: "Om Oss" - Team members and info.
- `contact.html`: Contact form and info.
- `join.html`: Recruitment page.
- `news.html`: News feed and updates.
- `rov.html`: Technical details about the ROV K2.
- `sponsors.html`: List of partners and sponsors.
- `tac-challenge.html`: Information about the TAC Challenge.
- `login.html`, `equipment.html`, `storage.html`: Internal/Utility pages.

#### `en/` (English Content)
Mirrors the root structure for English localization.
- `index.html`: English landing page.
- `pages/`: Contains English versions of the pages listed above (e.g., `about.html`, `contact.html`).

#### `css/` (Stylesheets)
- **Core**: `site.css`, `custom.css` (global overrides), `variables.css`.
- **Components**: `header.css`, `footer.css`, `carousel.css`, `waves.css` (animations).
- **Page Specific**: `about.css`, `contact.css`, `equipment.css`, `login.css`, `news.css`, `rov.css`, `sponsors.css`, `storage.css`, `tac-challenge.css`.

#### `js/` (JavaScript)
- **Core**: `header.js`, `footer.js` (dynamic loading), `service-worker-register.js`.
- **Features**:
  - `members.js`: Loads and renders member profiles from JSON.
  - `github-projects.js`: Fetches and displays GitHub repositories.
  - `ui-gallery.js`: Handles the UI mockup gallery on the ROV page.
  - `news-render.js`, `news.js`: Renders news items.
  - `carousel.js`, `hero-scroll.js`, `waves.js`: Visual effects and interactivity.

#### `data/` (Dynamic Content)
- `members.json`: JSON database of team members. See [Member Data Management](#member-data-management).

#### `images/` (Assets)
Organized by category:
- `carousel/`: Images for the main page slider.
- `profie_shared/`: Team member profile pictures.
- `project/`: Project screenshots and diagrams.
- `sponsors/`: Sponsor logos.
- `uiasub/`: UiASub branding, icons, and the K2 ROV 3D model (`K2-Rov.glb`).
- `tac-challange/`: Images for the TAC Challenge page.

---

## Member Data Management

The "About Us" page (`pages/about.html`) dynamically loads member profiles from a JSON file. This makes it easy to add, remove, or update members without touching the HTML code.

### Data File
- **Path**: `data/members.json`
- **Image Path**: `images/profie_shared/`
- **Format**: JSON Array of Member Objects

### Member Object Structure

Each member in the list is defined by the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `id` | Number | Unique identifier for the member (e.g., `12`). |
| `image` | String | Filename of the profile picture in `images/profie_shared/`. |
| `name` | String | Full name of the member. Use "Medlem" for generic placeholders. |
| `role_no` | String | Role title in Norwegian (e.g., "Leder", "Data"). |
| `role_en` | String | Role title in English (e.g., "Leader", "Data"). |
| `group` | String | The section ID the member belongs to. |
| `_comment` | String | *Optional*. Use this field to leave internal notes. |

### Groups (Sections)

Members are automatically grouped into sections on the page based on their `group` ID. The valid groups are:

1. **`leadership`** (Ledelse / Leadership)
2. **`data`** (Data)
3. **`electronics`** (Elektronikk / Electronics)
4. **`mechanical`** (Mekanisk / Mechanical)
5. **`marketing`** (Markedsføring / Marketing)
6. **`members`** (Medlemmer / Members)

---

## Authentication & Internal Tools

The website includes restricted internal tools for equipment management (`pages/equipment.html`) and storage tracking (`pages/storage.html`). Access is controlled via Discord OAuth and Supabase.

### Authentication Flow

1.  **Login**: Users click "Logg Inn" (or "Log In") in the header, which redirects to `pages/login.html`.
2.  **Discord OAuth**: The login button triggers a redirect to Supabase's OAuth provider for Discord.
3.  **Role Verification**:
    *   Upon successful login, Supabase returns an `access_token`.
    *   The client (`js/login.js`) sends this token to a Supabase Edge Function (`discord-role-sync`).
    *   The Edge Function verifies if the user has the required Discord role (e.g., "Member" or "Leadership").
4.  **Session**: If verified, the token is stored in `localStorage` and the user is redirected to the internal tool.

### Key Files

*   **`js/login.js`**: Handles the OAuth redirect and initial token verification.
*   **`js/header.js`**: Checks login status on every page load (cached for 5 minutes) to update the header link (Log In vs. Logged In).
*   **`js/equipment.js`**: Manages the equipment inventory interface. It uses the stored token to make authenticated requests to the Edge Function for CRUD operations (Add, Assign, Return, Delete).

### Security Note
All sensitive operations (database reads/writes) are performed server-side within the Supabase Edge Function. The client only holds an access token, which is validated on every request.

---

## Styling & CSS

- **Frameworks**: Bootstrap 5 is the core framework. Tailwind CSS is also integrated for utility-first styling.
- **Customization**:
  - `css/custom.css` contains global custom styles and animations (like the `underwater` effect).
  - Page-specific CSS files (e.g., `rov.css`) should be used for styles unique to a single page.

## JavaScript & Logic

- **Dynamic Loading**: The header and footer are loaded dynamically by `header.js` and `footer.js` to ensure consistency across all pages.
- **Localization**: Scripts like `members.js` and `ui-gallery.js` automatically detect the language (English or Norwegian) based on the URL path (`/en/`) or `<html>` lang attribute.

## Development Workflow

1. **Edit**: Make changes to HTML, CSS, JS, or JSON files.
2. **Test**: Preview changes locally using a local server.
3. **Commit**:
    ```sh
    git add .
    git commit -m "Brief description of changes"
    ```
4. **Push**: Push changes to GitHub to deploy.

## Contributing

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature-name`).
3. Commit your changes.
4. Push to your fork and open a Pull Request.

## Contact

- **Email**: <uia.submerged@gmail.com>
- **Instagram**: [@uia.sub](https://www.instagram.com/uia.sub/)
- **LinkedIn**: [UiASub](https://no.linkedin.com/company/uiasub)

---
*© UiASub — Exploring the depths, engineering the future!*
