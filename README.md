# Elementum — React implementation

A componentized React rebuild of the Elementum landing page (hero, approach/services
feature rows, offer list, testimonials, newsletter, footer), built with Vite.

## Run it

```bash
npm install
npm run dev      # local dev server
npm run build    # production build to /dist
```

## Structure

```
src/
  index.css               design tokens + all styles (mobile-first, breakpoints at 640/720/860/900/1024)
  App.jsx                 page composition
  components/
    Navbar.jsx             sticky nav, hamburger menu below 860px
    Hero.jsx                headline, callout, avatar cluster
    AvatarCluster.jsx       scattered placeholder avatars (data-driven, reusable)
    Avatar.jsx              single avatar circle (initials + tone palette)
    Approach.jsx            "Tomorrow.../See how..." feature rows
    FeatureRow.jsx          reusable copy+visual row, used twice with different props
    Services.jsx            "What we can offer you" list, data-driven from an array
    Testimonials.jsx        client quote framed by avatar clusters
    Newsletter.jsx          subscribe form with basic client-side validation/feedback
    Footer.jsx              link columns, data-driven from an array
    Underline.jsx           reusable hand-drawn underline SVG under emphasised words
    Squiggle.jsx            reusable connective squiggle SVG
```

## Notes on decisions

- **No stock photography.** The original design's headshots are decorative filler, not
  real content, so they're replaced with lightweight generated avatar placeholders
  (colored circles + initials) — no external image requests, no licensing questions,
  and the component is fully data-driven (swap in real photos later by changing `Avatar`
  to render an `<img>` when a `src` prop is present).
- **Copy was cleaned up** from the source mockup (which had placeholder typos like
  "hghappens" / "hasnt") into short, plain sentences.
- **Typography:** Bricolage Grotesque (display) paired with Inter (body/UI) — a
  characterful, slightly organic display face that echoes the hand-drawn marker/underline
  motif, set against a plain, highly legible body face.
- **Signature elements:** the highlighter-marker word treatment, the wavy hand-drawn
  underline, and the coral connective squiggle between sections — used sparingly so they
  read as intentional accents rather than decoration.
- Layout is mobile-first; two-column/scattered layouts only activate at wider breakpoints.
- Hover states: nav links, "Read more" links (underline grows), service rows (row shifts
  + arrow slides), subscribe button (lifts + color shift).
- Reduced-motion is respected globally via a `prefers-reduced-motion` media query.
