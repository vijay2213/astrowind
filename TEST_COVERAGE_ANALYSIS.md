# Test Coverage Analysis

## Current State

**Test coverage: 0%.** This project has no test framework installed, no test configuration, and no test files. The CI pipeline (`actions.yaml`) has the `npm test` step commented out. The only automated quality checks are ESLint, Prettier, and `astro check`.

---

## Recommended Test Infrastructure

Install **Vitest** as the test framework (native Astro/Vite compatibility):

```bash
npm install -D vitest @testing-library/dom jsdom
```

Add a `vitest.config.ts`:

```ts
import { defineConfig } from 'vitest/config';
import { resolve } from 'path';

export default defineConfig({
  resolve: {
    alias: {
      '~': resolve(__dirname, './src'),
    },
  },
  test: {
    environment: 'jsdom',
    globals: true,
    include: ['src/**/*.test.ts', 'vendor/**/*.test.ts'],
  },
});
```

Add to `package.json` scripts:

```json
"test": "vitest run",
"test:watch": "vitest"
```

---

## Priority 1: Pure Utility Functions (High value, low effort)

These modules contain pure logic with no Astro framework dependencies, making them immediately testable with unit tests.

### `src/utils/utils.ts` — Formatters and helpers

| Function | Why test it | Suggested test cases |
|---|---|---|
| `trim(str, ch)` | Custom trim logic, not standard JS `.trim()` | Empty string; no match; single char; multiple chars; mixed leading/trailing |
| `toUiAmount(amount)` | Number formatting with K/M/B suffixes, branching logic | 0, 999, 1000, 1500, 999999, 1000000, 1500000, 1000000000, 1500000000, negative numbers, NaN |

### `src/utils/images-optimization.ts` — Image pipeline math

| Function | Why test it | Suggested test cases |
|---|---|---|
| `parseAspectRatio(val)` | Parses `"16:9"`, `"16/9"`, `1.777`, `null` — multiple code paths | String ratio with `:`, string ratio with `/`, decimal string, number, null, undefined, invalid string |
| `getSizes(width, layout)` | Layout-dependent CSS `sizes` attribute | Each layout type (`constrained`, `fixed`, `fullWidth`); missing width; missing layout |
| `getBreakpoints({width, breakpoints, layout})` | Responsive breakpoint calculation | `fullWidth` returns deviceSizes; `fixed` returns [w, 2w]; `constrained` filters by 2w; no width returns [] |
| `computeHeight(width, aspectRatio)` | Simple math but used everywhere | Standard values; fractional results; zero aspect ratio |
| `getStyle({...})` | CSS string generation for 6 layout modes | Each layout type; background URL vs color; missing values |

### `vendor/integration/utils/configBuilder.ts` — Configuration merging

| Function | Why test it | Suggested test cases |
|---|---|---|
| `getSite(config)` | Merges user config with defaults via lodash.merge | Empty config uses defaults; partial override; full override; `undefined` config |
| `getMetadata(config)` | Default SEO metadata | Empty config; title template override; robots override |
| `getI18N(config)` | i18n defaults | Default `en`/`ltr`; RTL language override |
| `getAppBlog(config)` | Blog feature flags and routing config | Disabled blog; custom permalink pattern; custom pagination |
| `getUI(config)` | Theme defaults | Default `system`; override to `dark` |
| `getAnalytics(config)` | Analytics config merging | No GA ID; custom ID; partytown toggle |

---

## Priority 2: URL/Permalink Logic (High value, medium effort)

These functions depend on the `astrowind:config` virtual module, which needs to be mocked.

### `src/utils/permalinks.ts` — Routing and URL building

| Function | Why test it | Suggested test cases |
|---|---|---|
| `cleanSlug(text)` | Slug generation via limax | Accented characters; spaces; nested paths like `"foo/bar baz"`; empty string |
| `trimSlash(s)` | Removes leading/trailing slashes | `"/foo/"` → `"foo"`; `"/"` → `""`; `""` → `""` |
| `createPath(...params)` | Path assembly with trailing slash config | Multiple segments; empty segments filtered; trailing slash on vs off |
| `getPermalink(slug, type)` | Route type dispatcher (page, blog, category, tag, post, asset, home) | Each type; absolute URL passthrough (`https://`); `#` anchor passthrough; `javascript:` passthrough |
| `getCanonical(path)` | Canonical URL with trailing slash normalization | Trailing slash = true adds `/`; trailing slash = false strips `/`; empty path |
| `applyGetPermalinks(menu)` | Recursive menu href resolution | Nested menu with string hrefs; object hrefs with `type: 'home'`, `type: 'blog'`, `type: 'asset'`; deeply nested arrays |

### `src/utils/blog.ts` — Permalink generation

| Function | Why test it | Suggested test cases |
|---|---|---|
| `generatePermalink({id, slug, publishDate, category})` | Pattern-based URL generation with date variables | `%slug%` replacement; `%year%/%month%/%day%` replacement; `%category%` with and without category; empty segments filtered |

---

## Priority 3: Blog Data Processing (High value, higher effort)

These require mocking `astro:content` (`getCollection`, `render`).

### `src/utils/blog.ts` — Post fetching and filtering

| Function | Why test it | Suggested test cases |
|---|---|---|
| `fetchPosts()` | Caching behavior, sort order, draft filtering | Returns posts sorted by date descending; filters out drafts; caches result after first call |
| `findPostsBySlugs(slugs)` | Slug-based lookup | Finds matching posts; preserves input order; handles non-array input; handles missing slugs |
| `findPostsByIds(ids)` | ID-based lookup | Same as above but with IDs |
| `findLatestPosts({count})` | Slice of most recent posts | Default count (4); custom count; count > total posts; empty posts |
| `getRelatedPosts(post, maxResults)` | Relevance scoring algorithm | Same category scores +5; matching tags score +1 each; excludes original post; respects maxResults limit; post with no tags/category |
| `getStaticPathsBlogCategory(paginate)` | Category extraction + pagination | Multiple posts in same category; posts with no category; pagination boundaries |
| `getStaticPathsBlogTag(paginate)` | Tag extraction + pagination | Shared tags across posts; posts with no tags; pagination |

---

## Priority 4: Markdown/Rehype Plugins (Medium value, medium effort)

These require building AST fixtures.

### `src/utils/frontmatter.ts`

| Function | Why test it | Suggested test cases |
|---|---|---|
| `readingTimeRemarkPlugin()` | Reading time injected into frontmatter | Short text (< 1 min rounds up to 1); long text; empty text |
| `responsiveTablesRehypePlugin()` | Wraps `<table>` in overflow div | Tree with table element gets wrapped; non-table elements unchanged; multiple tables |
| `lazyImagesRehypePlugin()` | Adds `loading="lazy"` to `<img>` | img tags get lazy loading; nested img tags; non-img elements unchanged |

---

## Priority 5: Image Resolution (Medium value, higher effort)

### `src/utils/images.ts`

| Function | Why test it | Suggested test cases |
|---|---|---|
| `findImage(imagePath)` | Multi-source image resolution | Returns non-strings as-is; HTTP URLs returned as-is; `~/assets/images/...` paths resolved via glob; unknown paths return null |
| `adaptOpenGraphImages(openGraph)` | OG image optimization pipeline | No images returns unchanged; CDN-compatible images use unpic; local images use Astro optimizer; missing image URL returns empty |

---

## Priority 6: Integration / E2E Tests (Lower priority)

If resources allow, consider adding Playwright for critical user paths:

- Blog list page renders with pagination links
- Blog post page renders title, content, and metadata
- Category and tag pages filter correctly
- RSS feed (`/rss.xml`) returns valid XML
- 404 page renders
- Dark mode toggle works
- Navigation links resolve correctly
- Mobile menu opens/closes

---

## Summary

| Priority | Area | Files | Estimated test count | Effort |
|---|---|---|---|---|
| **P1** | Pure utility functions | `utils.ts`, `images-optimization.ts`, `configBuilder.ts` | ~40 tests | Low |
| **P2** | URL/permalink logic | `permalinks.ts`, `blog.ts` (permalink) | ~25 tests | Medium |
| **P3** | Blog data processing | `blog.ts` (fetching, filtering, scoring) | ~30 tests | Medium-High |
| **P4** | Markdown plugins | `frontmatter.ts` | ~10 tests | Medium |
| **P5** | Image resolution | `images.ts` | ~10 tests | Medium-High |
| **P6** | E2E / Integration | Pages, navigation, RSS | ~10 tests | High |

**Recommended starting point:** P1 gives immediate value with ~40 unit tests across three files, no mocking of Astro internals required. This alone would cover the most bug-prone logic (number formatting, aspect ratio parsing, breakpoint calculation, config merging).
