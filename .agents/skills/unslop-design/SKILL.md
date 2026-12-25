---
name: unslop-design
description: Use before drafting UI and for the first feedback pass on UI design, frontend screens, mockups, pages, landing pages, and visual audits. Cut redundant copy and decoration, then check hierarchy, layout, data, icons, and motion before review or release.
---

# Unslop design

## When to use

Before drafting any UI, identify the decision the reader needs to make.
Open the design system if one exists, inspect the current render, and
trace the data in rule 6. Pick a difficult record for the first draft.

Make **the delete round** your first feedback pass on every draft.
Run it before requesting design review or shipping. Remove the tells
below, render again, then adjust what remains. Finish with the audit.

## On this site

Follow the inline styles in `index.html`. Keep Inter as the primary
face and reserve Geist Mono for existing labels and metadata. Step from
`--ink` to `--muted` for secondary copy. Check contrast before using
`--faint`. Keep `--signal` for accents. This page is static. Use its
actual post titles, dates and project descriptions at phone width.
Preserve the inline company marks from `assets/` and their accessible names.

## The Slop List

1. **Eyebrows.** Cut generic all-caps kickers above headings.
2. **Pulse icons.** Stop pulsing dots and icons. Allow a pulse only for
   a live activity state explicitly defined by the design system.
3. **Glowing text.** Remove neon halos. Fix the foreground contrast.
4. **Section naming.** Delete scaffolding like “FEATURES” and “SECTION 01”.
5. **Decorative separators.** Remove rules between sections when a
   larger gap already shows the boundary.
6. **Mixed typefaces.** Remove stray serif headings from a sans product.
7. **Emoji and Unicode chrome.** Replace pictograms and symbol separators
   with proper icons or space.
8. **Scroll reveals.** Make content visible without a fade-up on scroll.
9. **Default icons.** Question automatic Lucide installs on new sites.
   Remove hand-drawn SVGs mixed into a library.
10. **Purple gradients.** Strip unrequested purple and off-palette washes.

## 1. Delete the text and name things concretely

Hide one line at a time. Can someone still tell what happened, what
they can do, and what the action will cost? If yes, cut the line.

- Under “Invite a teammate”, drop “Enter their email below to invite
  them”. Keep the Email label and the invitation's access level.
- Above a chart titled “Requests per day”, cut “This chart shows daily
  requests”. Keep the time range, units and any gaps in collection.
- If the navigation and panel repeat a title, keep one visible heading.
  Preserve accessible names, heading structure and recovery instructions.

Never use emoji or raw symbols such as `→`, `·`, `✓` or `•` in UI chrome.
Split “Brand name · 3h” into separate name and time elements with a gap.
Let the name wrap while the time stays intact. Preserve user content.

Name tokens, classes and components for the control, state or job.
Use `button-hover`, `border-focus` and `InviteButton`. Replace a vague
name like `button-quiet` with the actual role, such as `button-secondary`.

## 2. Use one typeface and fewer sizes

Choose one UI family. If the brand reserves serif for a marketing hero
`h1`, forbid it in product UI. Check the diff for font imports, family
overrides and shared heading styles that could leak across surfaces.

Start with three or four steps. On a new screen, try 20px for the title,
16px for headings and primary content, and 14px for metadata (or use
the repository's defined type scale).

On a chat or form screen with a single input, use an ordinary heading for the
prompt. A semantic `h1` needn't occupy 32px. Keep the sender and time
at the same size and step the time down one neutral shade. Squint at
the render to see whether the message still reads first.

## 3. Group by proximity and align nested corners

Use the spacing scale for every gap and inset. If the scale jumps from
16px to 20px, replace every 18px spacing literal. Choose 16px within a
group or 20px between groups. Use the project's actual steps.

Apply the **principle of proximity**. A label should sit closer to its
input than to the previous field. Try 4px from label to input and 16px
between fields. Keep an error with its field. Compare the rendered
heights of neighboring buttons and inputs against the control tokens.

For nested rounded rectangles with an even inset, align the centers of
the two arcs. Measure from the outer edge to the inner shape's edge.

**`outer_radius = inner_radius + padding`**

- A 12px inner radius with 8px padding needs a 20px outer radius.
- Count any border in the total inset. A 1px border plus 8px of space
  measures 9px edge to edge.

Choose the two radius tokens and the inset together. Snap to a combination
that satisfies the equation. Equal radii with positive padding widen
the gap at the corners. If no tokens fit, simplify the nesting. Check
the gap along the curve at high zoom.

## 4. Give color a job

Reserve the strongest accent for one primary action per screen.
On an invite form, emphasize “Send invite”. Keep “Cancel” neutral.
Remove any wash or tint outside the palette. Never add purple by default.

Build hierarchy with a multi-step neutral ramp. Move a loud timestamp
one step toward the surface. Move a faint label or focus ring one step
away. Recheck contrast in both themes after each change.

Pair status color with a word or an established icon. Hide color and
check that a failed job still looks different from a queued one.

## 5. Use one icon system and size it in context

On greenfield projects and marketing sites without a prescribed set,
prefer Phosphor Icons, Hugeicons or Tabler. Compare the same few actions
at their intended size and pick one family. Skip the automatic Lucide
install.

In an existing codebase with a locked icon system, keep its single library
and wrapper (and retain native SF Symbols where iOS controls use them).
Never add a second pack or hand-draw matching SVGs. Explicit brand
marks and dedicated product glyphs are separate assets.

- Inline, match a chevron to the visible letter height. Reduce it if
  the arrow draws the eye before the link.
- In an icon-only button, center the glyph in a generous hit target.
  Use the platform control height, give the button an accessible name
  and tap near each edge to confirm the whole button responds.

## 6. Design with real data, logos and backend limits

Read the backend handler, API contract and database schema before
drawing the happy path. Check nullability, length limits, ordering,
pagination and which actions the current user can take.

Inspect an authorized sample. Reproduce its shape locally with private
values removed. Keep long names, uneven counts, missing fields and
outliers. Use official brand marks at their real aspect ratios.

- Try the longest name beside an error and a retry action at phone width.
- Plot the spike and the quiet days. Leave missing observations distinct
  from zero. Avoid invented smooth curves and tidy round totals.
- Render loading, empty, partial and failed responses. Offer Retry only
  when the operation can actually be repeated.

## 7. Move only what changes

Use subtle motion to connect states or explain a change in geometry.
When a row expands, let the details and following rows move together.
Keep surrounding controls stable. Leave ordinary scrolling alone.

Start with the system timing. Try a shorter duration and compare both
at normal speed. Reverse halfway through. Remove jumps, delayed input
and any wait before the next action becomes available.

Honor `prefers-reduced-motion` and the native reduced motion setting.
Skip travel and show the final state immediately. Check that focus,
selection and completion remain apparent without animation.

## Pre-Ship 60-Second Unslop Audit

Before calling UI ready, compare rendered screenshots side by side in
light and dark on desktop and mobile. For inputs, include the keyboard
open and closed. Use the live render for interaction checks.

1. Can you cut another eyebrow, repeated title or line of narration?
2. Do groups read clearly without decorative rules, glows or washes?
3. Do one UI family and a tight scale put the task first?
4. Are gaps on scale, labels close and adjacent controls aligned?
5. Do nested curves share a center and keep an even gap?
6. Is one action primary, with legible metadata, status and focus?
7. Is chrome free of emoji and raw symbols, with one consistent icon set?
8. Are inline icons subordinate and icon buttons easy to hit?
9. Do actual logos, outliers, long strings, errors and empty states fit?
10. Does motion explain a change and still work with reduced motion?

Fix misses and recapture the affected views before review.

Adapted from [Hewar’s “How I unslop design”](https://x.com/hewarsaber/status/2133864530132214094)
and its embedded posts on concentric corners and icon libraries.
