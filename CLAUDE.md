# CLAUDE.md - AI Assistant Guide

This document provides comprehensive guidance for AI assistants working with this codebase. It describes the project structure, development workflows, conventions, and best practices to follow.

---

## Project Overview

**Project Name:** womens-base-20250705
**Type:** Netflix-style movie/TV streaming discovery application
**Framework:** React 19.1.0 + Vite 6.0.0
**API:** The Movie Database (TMDB) API
**Language:** Japanese (ja-JP) - All UI text and API responses
**Purpose:** Educational project for AI-driven development workshop (Vibe Coding)

### Tech Stack
- **Frontend:** React 19 (with React Router DOM 7.6.3)
- **Build Tool:** Vite 6.0.0
- **HTTP Client:** Axios 1.10.0
- **State Management:** React Context API + localStorage
- **Styling:** Vanilla CSS with CSS Custom Properties
- **Linting:** ESLint 9.29.0

---

## Directory Structure

```
womens-base-20250705/
├── index.html                 # Entry HTML template
├── package.json              # Dependencies and scripts
├── vite.config.js           # Vite configuration
├── eslint.config.js         # ESLint configuration
├── .env.sample              # Environment variable template
├── .gitignore               # Git ignore rules (includes .env)
├── README.md                # Project documentation
├── public/
│   └── logo.svg             # Static assets
└── src/
    ├── main.jsx             # React entry point
    ├── App.jsx              # Main app component (119 lines)
    ├── App.css              # Global component styles (1566 lines)
    ├── index.css            # Reset and root variables
    ├── api/
    │   └── tmdb.js          # TMDB API client (194 lines, 17 functions)
    ├── components/
    │   ├── Layout/
    │   │   └── Header.jsx   # Fixed header with navigation
    │   ├── Movie/
    │   │   ├── HeroSection.jsx      # Featured movie display
    │   │   ├── MovieRow.jsx         # Horizontal movie grid
    │   │   └── MovieDetails.jsx     # Movie detail modal
    │   └── User/
    │       ├── MyPage.jsx           # User dashboard (5 tabs)
    │       ├── ProfileSection.jsx   # Profile display/edit
    │       ├── WatchListSection.jsx # Watch later list
    │       ├── HistorySection.jsx   # View history
    │       └── SettingsSection.jsx  # User settings
    └── context/
        └── UserContext.jsx  # Global state management (274 lines)
```

---

## Key Files and Their Purposes

### Entry Points
- **`/index.html`** - Root HTML with `<div id="root">` and script loader
- **`/src/main.jsx`** - React 19 entry using `createRoot()` with StrictMode
- **`/src/App.jsx`** - Main application component, routing logic, state coordination

### Configuration Files
- **`package.json`** - Project metadata, dependencies, scripts
- **`vite.config.js`** - Minimal Vite config with React plugin
- **`eslint.config.js`** - ESLint rules (React Hooks, React Refresh)
- **`.env.sample`** - Template for `VITE_TMDB_API_KEY` (copy to `.env`)

### Core Application Files
- **`/src/api/tmdb.js`** - Centralized TMDB API integration
- **`/src/context/UserContext.jsx`** - Global state with localStorage persistence
- **`/src/App.css`** - All component styles (monolithic CSS file)
- **`/src/index.css`** - CSS reset, custom properties, scrollbar styling

---

## Development Workflows

### Environment Setup
```bash
# 1. Copy environment template
cp .env.sample .env

# 2. Add TMDB API key to .env
echo "VITE_TMDB_API_KEY=your_api_key_here" > .env

# 3. Install dependencies
npm install

# 4. Start development server
npm run dev
```

### Available Scripts
```bash
npm run dev      # Start Vite dev server (http://localhost:5173)
npm run build    # Production build to dist/
npm run preview  # Preview production build
npm run lint     # Run ESLint on all .js/.jsx files
```

### Git Workflow
- **Branch naming:** Feature branches start with `claude/`
- **Commit messages:** In Japanese, descriptive of changes
- **Push command:** Always use `git push -u origin <branch-name>`
- **Main branch:** Check git status for current main branch reference

### Making Changes
1. **Read before modifying** - Always read files before editing
2. **Use existing patterns** - Follow established component/styling patterns
3. **Test locally** - Run `npm run dev` and verify changes
4. **Lint before commit** - Run `npm run lint` to catch issues
5. **Keep styles in App.css** - Don't create new CSS files

---

## Code Conventions and Patterns

### File Naming
- **Components:** PascalCase (e.g., `MovieDetails.jsx`, `HeroSection.jsx`)
- **Utilities:** camelCase (e.g., `tmdb.js`)
- **Styles:** lowercase with extension (e.g., `App.css`, `index.css`)

### Component Structure
```jsx
// Standard component pattern
import React, { useState, useEffect } from 'react';
import { useUser } from '../context/UserContext';

function ComponentName() {
  const { contextMethod } = useUser();
  const [state, setState] = useState(initialValue);

  useEffect(() => {
    // Side effects
  }, [dependencies]);

  const handleAction = () => {
    // Event handler
  };

  return (
    <div className="component-name">
      {/* JSX */}
    </div>
  );
}

export default ComponentName;
```

### Naming Conventions
- **Components:** PascalCase files in categorized directories
- **Event handlers:** `handle{Action}` (e.g., `handleMovieClick`, `handleBackToHome`)
- **Custom hooks:** `use{Feature}` (e.g., `useUser`)
- **CSS classes:** kebab-case (e.g., `.movie-card`, `.hero-section`)
- **State variables:** camelCase (e.g., `selectedMovie`, `showMyPage`)

### Event Handling Patterns
```jsx
// Stop propagation for nested click handlers
<div onClick={handleCardClick}>
  <button onClick={(e) => { e.stopPropagation(); handleButtonClick(); }}>
    Click me
  </button>
</div>

// Conditional handlers
const handleToggle = (item, shouldAdd) => {
  shouldAdd ? addToList(item) : removeFromList(item);
};
```

### Error Handling
```jsx
// Image fallback pattern
<img
  src={imageUrl || 'https://via.placeholder.com/300x450?text=No+Image'}
  onError={(e) => e.target.src = 'https://via.placeholder.com/300x450?text=No+Image'}
  alt={title}
/>

// API error handling
try {
  const response = await apiFunction();
  // Handle response
} catch (error) {
  console.error('Error:', error);
  // Fallback behavior
}
```

---

## API Integration (TMDB)

### Configuration
- **Base URL:** `https://api.themoviedb.org/3`
- **API Key:** Stored in `.env` as `VITE_TMDB_API_KEY`
- **Access:** `import.meta.env.VITE_TMDB_API_KEY`
- **Language:** All requests include `language: 'ja-JP'`
- **HTTP Client:** Axios instance in `/src/api/tmdb.js`

### Available API Functions

**Listing Functions (8):**
```javascript
getTrending(mediaType, timeWindow)  // mediaType: 'movie'|'tv'|'all', timeWindow: 'day'|'week'
getPopularMovies()                  // Popular movies
getPopularTV()                      // Popular TV series
getTopRatedMovies()                 // Highest rated movies
getTopRatedTV()                     // Highest rated TV
getUpcomingMovies()                 // Upcoming releases
getNowPlayingMovies()               // Currently in theaters
getOnTheAirTV()                     // Currently airing TV
```

**Detail Functions (4):**
```javascript
getMovieDetails(movieId)            // Full movie metadata
getTVDetails(tvId)                  // Full TV show metadata
getMovieCredits(movieId)            // Cast/crew information
getTVCredits(tvId)                  // TV show cast/crew
```

**Recommendation Functions (4):**
```javascript
getMovieRecommendations(movieId)    // Suggested similar movies
getTVRecommendations(tvId)          // Suggested similar shows
getSimilarMovies(movieId)           // Similar movies
getSimilarTV(tvId)                  // Similar TV shows
```

### Data Model
```javascript
// Movie object
{
  id: number,
  title: string,              // Movies have "title"
  poster_path: string,
  backdrop_path: string,
  overview: string,
  vote_average: number,
  release_date: string,
  // ... other TMDB fields
}

// TV object
{
  id: number,
  name: string,               // TV shows have "name"
  poster_path: string,
  backdrop_path: string,
  overview: string,
  vote_average: number,
  first_air_date: string,
  // ... other TMDB fields
}
```

### Image URLs
```javascript
// TMDB image pattern
const imageUrl = `https://image.tmdb.org/t/p/${size}${path}`;

// Common sizes: w200, w300, w500, w780, original
// Example:
`https://image.tmdb.org/t/p/w500${movie.poster_path}`
`https://image.tmdb.org/t/p/original${movie.backdrop_path}`
```

### Media Type Detection
```javascript
// Distinguish between movie and TV
const isMovie = item.title !== undefined;
const mediaType = isMovie ? 'movie' : 'tv';
const displayTitle = isMovie ? item.title : item.name;
```

---

## State Management (UserContext)

### Context Location
`/src/context/UserContext.jsx`

### Usage Pattern
```jsx
import { useUser } from '../context/UserContext';

function Component() {
  const {
    profile,
    watchList,
    myList,
    watchHistory,
    ratings,
    settings,
    updateProfile,
    addToWatchList,
    removeFromWatchList,
    isInWatchList,
    addToMyList,
    removeFromMyList,
    isInMyList,
    toggleMyList,
    addToWatchHistory,
    addRating,
    getRating,
    updateSettings
  } = useUser();

  // Use context methods
}
```

### Managed State

**Profile:**
```javascript
{
  name: string,
  email: string,
  avatar: string,
  joinDate: string,
  language: 'ja-JP' | 'en-US' | 'ko-KR' | 'zh-CN',
  region: string
}
```

**Watch List:** Array of movie/TV objects (watch later queue)

**My List:** Array of movie/TV objects (favorites/bookmarks)

**Watch History:** Array of `{item, watchedAt, mediaType}` (max 50, LIFO)

**Ratings:** Object `{[movieId]: rating}` (1-5 stars)

**Settings:**
```javascript
{
  autoplay: boolean,
  quality: 'auto' | 'high' | 'medium' | 'low',
  subtitles: boolean,
  notifications: boolean,
  emailNotifications: boolean,
  maturityRating: 'all' | 'pg13' | 'r' | 'adult'
}
```

### Persistence
- **Storage:** localStorage with JSON serialization
- **Keys:** `netflix-profile`, `netflix-watchlist`, `netflix-mylist`, `netflix-history`, `netflix-ratings`, `netflix-settings`
- **Auto-save:** Every state change triggers localStorage update
- **Auto-load:** Component mount loads from localStorage

### Common Operations
```jsx
// Check if item is in list
const inWatchList = isInWatchList(movie.id);

// Toggle item in my list
toggleMyList(movie, 'movie');

// Add to watch history
addToWatchHistory(movie, 'movie');

// Update user profile
updateProfile({ ...profile, name: 'New Name' });
```

---

## Styling Conventions

### CSS Architecture
- **No CSS-in-JS** - Pure vanilla CSS
- **No CSS Modules** - Global CSS files
- **No Tailwind** - Custom classes only
- **Monolithic styles** - All component styles in `/src/App.css`

### Design System (Netflix Theme)

**Color Palette:**
```css
--netflix-red: #e50914;        /* Primary accent */
--netflix-black: #141414;      /* Background */
--netflix-dark-gray: #181818;  /* Cards/sections */
--netflix-gray: #333333;       /* Borders */
--netflix-light-gray: #b3b3b3; /* Secondary text */
--netflix-white: #ffffff;      /* Primary text */
```

**Access in CSS:**
```css
.my-component {
  background-color: var(--netflix-black);
  color: var(--netflix-white);
  border: 1px solid var(--netflix-gray);
}
```

### Common Patterns

**Card Hover Effect:**
```css
.movie-card {
  transition: transform 0.3s ease;
}

.movie-card:hover {
  transform: scale(1.05);
}
```

**Gradient Overlay:**
```css
.hero-section::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to top,
    rgba(0, 0, 0, 0.8) 0%,
    rgba(0, 0, 0, 0) 60%
  );
}
```

**Responsive Breakpoints:**
```css
/* Mobile: < 768px */
@media (max-width: 768px) {
  /* Mobile styles */
}

/* Tablet: 768-1024px */
@media (min-width: 768px) and (max-width: 1024px) {
  /* Tablet styles */
}

/* Desktop: > 1024px */
@media (min-width: 1024px) {
  /* Desktop styles */
}
```

### Layout Patterns

**Flexbox for Navigation:**
```css
.header-nav {
  display: flex;
  align-items: center;
  gap: 1rem;
}
```

**Grid for Movie Lists:**
```css
.movie-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 1rem;
}
```

---

## Routing and Navigation

### Current Implementation
- **No real routing** - State-based view switching in App.jsx
- **State variables:**
  - `showMyPage` - Controls Home vs MyPage view
  - `selectedMovie` + `selectedMediaType` - Opens MovieDetails modal

### Navigation Handlers
```jsx
// In App.jsx
const handleMyPageClick = () => setShowMyPage(true);
const handleBackToHome = () => setShowMyPage(false);
const handleMovieClick = (movie, mediaType) => {
  setSelectedMovie(movie);
  setSelectedMediaType(mediaType);
};
const handleCloseDetails = () => {
  setSelectedMovie(null);
  setSelectedMediaType(null);
};
```

### View Structure
```jsx
{showMyPage ? (
  <MyPage onBackToHome={handleBackToHome} />
) : (
  <>
    <HeroSection onMovieClick={handleMovieClick} />
    <MovieRow title="人気の映画" onMovieClick={handleMovieClick} />
    {/* More rows */}
  </>
)}

{selectedMovie && (
  <MovieDetails
    movie={selectedMovie}
    mediaType={selectedMediaType}
    onClose={handleCloseDetails}
  />
)}
```

---

## Common Tasks for AI Assistants

### Adding a New Movie Row
1. **Location:** Add in `/src/App.jsx` within the main view section
2. **Pattern:**
```jsx
<MovieRow
  title="Row Title in Japanese"
  fetchFunction={getTrendingMovies} // or custom async function
  onMovieClick={handleMovieClick}
/>
```
3. **Custom fetch function:**
```jsx
const fetchCustomMovies = async () => {
  const response = await apiFunction();
  return response.data.results;
};
```

### Adding a New API Function
1. **Location:** `/src/api/tmdb.js`
2. **Pattern:**
```javascript
export const getFunctionName = async (params) => {
  try {
    const response = await api.get('/endpoint', { params: { ...params } });
    return response;
  } catch (error) {
    console.error('Error in getFunctionName:', error);
    throw error;
  }
};
```
3. **Import in component:** `import { getFunctionName } from '../api/tmdb';`

### Adding a New Component
1. **Choose directory:**
   - Layout components → `/src/components/Layout/`
   - Movie/content → `/src/components/Movie/`
   - User features → `/src/components/User/`
2. **Create file:** `ComponentName.jsx`
3. **Add styles:** Append to `/src/App.css`
4. **Follow patterns:** Use existing component structure as template

### Modifying User State
1. **For new state field:**
   - Add to initial state in `UserContext.jsx`
   - Create getter/setter methods
   - Add localStorage persistence
2. **For new method:**
   - Define in `UserContextProvider`
   - Add to context value object
   - Export for component use

### Styling a New Component
1. **Add classes to JSX:**
```jsx
<div className="component-name">
  <div className="component-name__child">Content</div>
</div>
```
2. **Add styles to App.css:**
```css
.component-name {
  /* Container styles */
}

.component-name__child {
  /* Child styles */
}

.component-name:hover {
  /* Hover state */
}
```
3. **Use CSS variables:** Reference `--netflix-*` colors
4. **Add responsive styles:** Include media queries for mobile/tablet

### Debugging Issues
1. **API not working:**
   - Check `.env` file exists with valid `VITE_TMDB_API_KEY`
   - Verify API key in TMDB account dashboard
   - Check browser console for CORS/network errors
   - Confirm `language: 'ja-JP'` in API params

2. **State not persisting:**
   - Check localStorage in browser DevTools
   - Verify JSON serialization doesn't fail
   - Ensure UserContext wraps component tree in `main.jsx`

3. **Styles not applying:**
   - Confirm class names match CSS file
   - Check CSS specificity (more specific selectors win)
   - Verify no typos in custom properties
   - Clear browser cache for Vite HMR issues

4. **Component not rendering:**
   - Check React DevTools for component tree
   - Verify imports are correct (named vs default exports)
   - Check conditional rendering logic
   - Look for JavaScript errors in console

---

## Important Notes for AI Assistants

### Do's
- **Always read files before modifying** - Understand context first
- **Follow existing patterns** - Consistency is key
- **Use Japanese for UI text** - This is a Japanese-language app
- **Test changes locally** - Run `npm run dev` to verify
- **Keep styles in App.css** - Don't create new CSS files
- **Use context methods** - Don't manipulate state directly
- **Handle loading/error states** - Provide good UX
- **Add proper dependencies** - useEffect dependency arrays must be complete
- **Stop event propagation** - For nested interactive elements
- **Provide image fallbacks** - Handle missing TMDB images

### Don'ts
- **Don't skip reading files** - Always read before editing
- **Don't create unnecessary files** - Use existing structure
- **Don't mix languages** - Keep Japanese UI consistent
- **Don't ignore ESLint** - Run linter before committing
- **Don't hardcode API keys** - Always use environment variables
- **Don't modify context directly** - Use provided methods
- **Don't create inline styles** - Use CSS classes
- **Don't add TypeScript** - This is a JavaScript project
- **Don't add CSS frameworks** - Stick with vanilla CSS
- **Don't over-engineer** - Keep solutions simple and focused

### Code Quality Guidelines
- **Meaningful names** - Variables/functions should be self-documenting
- **Small functions** - Each function should do one thing well
- **DRY principle** - Don't repeat yourself, reuse components
- **Consistent formatting** - Follow existing indentation and spacing
- **Error boundaries** - Handle edge cases gracefully
- **Accessibility** - Use semantic HTML and ARIA when needed
- **Performance** - Avoid unnecessary re-renders and API calls

### Project-Specific Rules
1. **All text must be in Japanese** - UI labels, messages, comments
2. **TMDB API language is ja-JP** - Don't change this parameter
3. **localStorage is the persistence layer** - No backend/database
4. **Netflix aesthetic** - Follow Netflix design patterns
5. **Mobile-first responsive** - Ensure mobile compatibility
6. **No TypeScript** - This is a pure JavaScript project
7. **Vite conventions** - Use `import.meta.env` for environment variables

### Testing Checklist Before Committing
- [ ] Run `npm run dev` and verify app loads
- [ ] Test new features in browser
- [ ] Run `npm run lint` and fix any errors
- [ ] Check mobile responsiveness (resize browser)
- [ ] Verify images load or have fallbacks
- [ ] Test with empty localStorage (new user state)
- [ ] Check console for errors/warnings
- [ ] Verify Japanese text displays correctly

---

## Quick Reference

### File Paths (Absolute)
```
/home/user/womens-base-20250705/src/main.jsx
/home/user/womens-base-20250705/src/App.jsx
/home/user/womens-base-20250705/src/App.css
/home/user/womens-base-20250705/src/api/tmdb.js
/home/user/womens-base-20250705/src/context/UserContext.jsx
/home/user/womens-base-20250705/src/components/Layout/Header.jsx
/home/user/womens-base-20250705/src/components/Movie/HeroSection.jsx
/home/user/womens-base-20250705/src/components/Movie/MovieRow.jsx
/home/user/womens-base-20250705/src/components/Movie/MovieDetails.jsx
/home/user/womens-base-20250705/src/components/User/MyPage.jsx
```

### Common Imports
```javascript
// React hooks
import { useState, useEffect } from 'react';

// Context
import { useUser } from '../context/UserContext';
import { useUser } from './context/UserContext'; // from App.jsx

// API
import { getTrending, getPopularMovies } from '../api/tmdb';
import { getTrending, getPopularMovies } from './api/tmdb'; // from App.jsx

// Components
import Header from './components/Layout/Header';
import MovieRow from './components/Movie/MovieRow';
```

### Environment Variables
```bash
# .env file
VITE_TMDB_API_KEY=your_tmdb_api_key_here
```

```javascript
// Access in code
const apiKey = import.meta.env.VITE_TMDB_API_KEY;
```

### Useful Commands
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Lint JavaScript files
git status           # Check git status
git add .            # Stage all changes
git commit -m "msg"  # Commit with message
git push -u origin <branch>  # Push to remote
```

---

## Support and Resources

### Project Documentation
- **README.md** - Project overview and workshop steps
- **directorystructure.md** - Detailed directory structure
- **technologystack.md** - Technology stack details
- **.env.sample** - Environment variable template

### External Resources
- **TMDB API Docs:** https://developers.themoviedb.org/3
- **React 19 Docs:** https://react.dev
- **Vite Docs:** https://vite.dev
- **Axios Docs:** https://axios-http.com

### Workshop Steps (GitHub Issues)
- Step 1: Environment setup
- Step 2: TMDB API registration
- Step 3: Netflix-style app creation
- Step 4: Challenge tasks and customization

---

**Last Updated:** 2025-11-23
**Project Version:** 0.0.0
**For:** AI-driven development workshop (Women's Base)
