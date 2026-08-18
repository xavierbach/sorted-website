# Changelog

## [Build 105] — 2026-08-18
- **Reduced motion support** (previously none): `prefers-reduced-motion` now stops the cycling headline, CTA word cycler, floating phone and scroll-reveal transitions; the demo video is skipped in favour of a non-auto-advancing screenshot carousel (dots/swipe still work)
- **Nav/footer logo** now a 3KB `icon-64.png` (was the 96KB full-size `icon.png` rendered at ~28px) with explicit dimensions, on all pages
- Carousel dots gained `aria-label`s and their container is no longer `aria-hidden` (it holds interactive buttons)
- `og:image:width/height` metas; calendar-strip logos and EarlyHunt badge now `loading="lazy"`

## [Build 104] — 2026-08-18
- **Performance:** demo.mp4 re-encoded 9.1MB → 0.5MB (same 588px resolution, CRF 26, 30fps, faststart); added `poster="demo-poster.jpg"` and explicit width/height so the hero paints instantly with no layout shift
- **Assets:** Google Play badge now hosted locally (`google-play-badge.svg`) instead of hotlinked from Wikimedia
- **og-image.png regenerated** to match the redesigned site — new hero headline, brand font, phone mockup with current events-list screenshot (closes TODO item)
- **Legal pages brought up to date with the app:**
  - Privacy: iCloud/CloudKit sync disclosure (private database, only the user's Apple ID can access; OAuth tokens and imported documents not synced), Microsoft Outlook integration section, ICS/webcal feed subscriptions, App Attest replaces the "shared secret" description, stored source attachments listed, deletion now points to Settings → Reset All Data (which also clears the iCloud copy)
  - Terms: section 4 now covers both Google and Microsoft calendar integrations with revoke links and Microsoft Services Agreement reference
- **Support FAQs updated:** full import-type list (pasted text, web pages, ICS/webcal feeds, flight bookings, screenshots), new "Does Sorted sync between devices?" FAQ, corrected "delete all my data" answer for iCloud sync, "Settings → Profiles" → Profiles tab; FAQPage JSON-LD kept in sync
- **Homepage accuracy:** pricing cards swap "Multiple child profiles" (free in the app) for "Recurring events" (an actual Sorted+ feature); "Every format supported" card now mentions calendar feeds and flight bookings; "Private by design" card notes private iCloud sync
- **Consistency/meta:** Plus Jakarta Sans now loads on privacy/support/terms/404 (previously fell back to system fonts), theme-color + apple-touch-icon metas, sitemap lastmod dates

## [Build 103] — 2026-04-30
- Pricing section copy fix: "Free to start. Easy to keep going." with subtitle that names the actual offer ("Try Sorted free — 10 imports, no card, no account. Hooked? Sorted+ is just $1.99 a month or $17.99 a year") — replaces the misleading "most families never go near the limit" line that didn't fit a 10-import trial

## [Build 102] — 2026-04-30
- Added Pricing section with four tiers (AUD): Free Trial ($0, 10 imports to try), Sorted+ Monthly ($1.99/mo), Sorted+ Annual ($17.99/yr, highlighted as Most Popular · Save 25%), Sorted+ Lifetime ($79.99 once)
- Pricing card grid matches bento/use-case styling; featured Annual card has orange border, filled CTA, and white-on-orange "Most popular" badge
- Added "Pricing" link to nav
- Footnote on Import Boost ($2.99 add-on for Sorted+ subscribers — 125 extra imports for 30 days)
- Updated Schema.org JSON-LD `offers` to an array reflecting the four real App Store Connect product prices in AUD
- Responsive breakpoints: 4-up on desktop, 2-up at ≤860px, 1-up at ≤640px

## [Build 101] — 2026-04-19
- Conversion copy pass: parent-relief tone throughout, less tech language
- New meta title/description: "Never miss a school date again"
- Hero eyebrow, paragraph and cycling words updated
- How it Works, Use Cases and Features sections rewritten for clarity and warmth
- CTA cycle words updated (school/club/family/kinder/weekend); button updated to "Download on the App Store"
- Added "Built by a parent who got sick of missing school dates" trust line in CTA
- Calendar strip label updated to "Works with the calendar you already use"

## [Build 100] — 2026-04-19
- Full website redesign: new Plus Jakarta Sans font replacing system font stack
- Hero rebuilt as 2-column layout — cycling headline left, floating phone mockup right
- Phone mockup gains a subtle float animation and stronger shadow/glow
- Added "AI-powered for busy parents" eyebrow pill and trust signals row to hero
- Features section rebuilt as a 3-column bento grid with dark "Private by design" card
- Use Cases section background changed from #EBF2FF (off-brand blue) to warm #FDF5EE
- How it Works gains arrow connectors between steps; steps have hover lift effect
- Scroll-reveal animations added to all below-fold sections (IntersectionObserver)
- Calendar strip logos gain opacity treatment and hover state
- CTA gradient deepened and gains a radial glow overlay
- Fixed preview server (/tmp/sorted_preview.js) to respect PORT env variable

## [Build 99] — 2026-04-13
- Add EarlyHunt badge to footer with centered layout and hover opacity effect

## [Build 98] — 2026-04-10
- Add demo video that autoplays inside phone mockup, crossfading to screenshot carousel when finished
- Change Use Cases section background to light blue (#EBF2FF) with blue icons (#3A86FF) from brand kit
- Add Newsletter Summaries (Sorted+) feature card
- Update structured data description to reference Sorted+ subscription
