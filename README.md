# The Midnight Archive — Editorial Auth Portal (`login-page-v2`)

An editorial split-spread authentication portal inspired by private archival reading rooms and art monographs—built without SaaS templates, glassmorphism, or neon glows.

## Design Highlights

- **Deep Wine, Warm Ivory & Calibrated Brass**: Velvet wine folio cover (`#35151F`) paired with warm cotton-ivory ledger paper (`#F3EBDD`) on a midnight canvas (`#1B090F`). Muted brass (`#B99A63`) sits on dark wine surfaces (`6.15:1` AA), while burnished brass (`#735728` / `#8C6D38`) ensures WCAG AA contrast on ivory.
- **Literary Serif + Clean Grotesk**: Pairs `Baskervville` display headlines (with italic emphasis) and `Hanken Grotesk` UI controls, `tabular-nums` marginalia, and `16px` mobile-safe inputs.
- **Hairline Editorial Framing**: Single `1px` perimeter and spine rules with sharp `4px` archival corners and subtle gutter crease lighting instead of heavy blur shadows.
- **Refined Micro-Interactions**: Center-outward brass ink underline focus draw (`260ms`), `44×44px` accessible password show/hide toggle (`aria-pressed`), tactile CTA arrow glide, and staggered Sign In ↔ Request Access transitions.
- **Post-Interaction Validation & Accessibility**: Uses `:user-invalid` + synced `aria-invalid`, dynamic `aria-describedby`, a single polite `aria-live` announcer, `inert` view locking, custom `::selection` / `caret-color`, an intentional stacked mobile layout (`<= 820px`), and `@media (prefers-reduced-motion: reduce)`.
- **Transparent Static Preview**: All form submissions and recovery triggers clearly state local demo behavior without simulating real authentication.

## Versions Included

- **`index.html`**: Full production-craft edition with password visibility toggle, custom hairline checkbox, post-interaction inline error messages, polite live-region announcements, and inline demo status notices.

