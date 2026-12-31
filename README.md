# Logan Maelstrom — Portfolio v7.22

Dark, earthy, professional. You paint; the house is finished.
Edit **only** the `SITE` and `PROJECTS` data blocks in `index.html`
(search `TODO`). Never touch formatting, colors, or sizing.

## v7.22 changes
- **Articulated arm raised:** last link/end effector lifted level
  (no longer sagging down); end effectors now distinct and real —
  articulated arm gets a two-finger **claw gripper** (knuckle
  pivots, inner pads), SCARA gets a **vacuum suction cup**
  (stem, bellows, cup lip, vacuum port).
- **Roadmap snap click:** the same hover click now also plays
  when a snap settles a box center onto the middle — unless that
  same box just clicked crossing the center, so it never
  double-fires. Modular as `roadmapSnap` in `SITE.sounds.events`.

## v7.21 changes
- **Wireframe manipulators:** the Denavit–Hartenberg diagrams are
  replaced by original, detailed wireframe drawings drawn as a
  consistent pair (same brass/aluminum line work, bolt rings, hidden
  dashed edges, vents, gear teeth): articulated arm left facing
  inward, SCARA right facing inward, larger (640px), on the same
  background plane as the centered logo. No headings/labels, no
  spanning arc lines, no cursor movement. Servos sit at varied
  orientations; the SCARA end axis is prismatic only (twin rails,
  carriage, lead screw, gripper — no co-located servo).
- **Hover click quieter:** nav + Roadmap hover click volume
  0.70 → 0.30, matching the other sounds.
- **Sounds fully modular:** edit `SITE.sounds` in the data block —
  `enabled`, `masterVolume`, per-clip `enabled`/`file`/`volume`
  (swap any mp3 in `assets/sounds/`), `events` mapping UI actions
  to clips, per-synth `enabled`/`volume`. Nothing else to touch.
- **Tabs shortened everywhere:** About / Experience / Projects /
  Roadmap / Contact — nav and headings identical; About and
  Contact are the bookends.

## UI sounds (modest, organic, muteable)
Sounds unlock on the first tap/click anywhere (browser rule — no
permission popup; iPhone silent switch must be off). A glass
**Sound on/off** pill sits bottom-right; choice persists in
`localStorage`. Reduced-motion visitors default to sound OFF until
they turn it on. Hero slideshow stays silent.

Recorded clips (Creator Assets "Modern UI", stated copyright-free,
no credit required — cut from Logan's screen recording, tails/fades
added, peak-normalized modest; embedded in `index.html` so previews
work, same files in `assets/sounds/`):
- Project open (Projects) — sound 10, longer natural tail with slow fade (v7.18)
- Gallery image expand / step — sound 1
- Gallery unexpand — sound 8
- Project close — sound 11
- Roadmap — hover click (`assets/sounds/hover-click.mp3`, recording 2 sound 1, smooth fades) exactly when a box center crosses the display center (v7.19; user-driven only)
- Nav tabs / brand — same hover click (v7.19, replaces Paper nav)
- Roadmap snap settles on the middle — same hover click (v7.22; suppressed if that box just clicked crossing, no double-fire)

Custom synthesized picks fill the remaining gaps:
- About/social/contact links — Wood notch
- Résumé download — Sage chime
- Sound toggle itself — Brass toggle
- Experience matrix hover — same hover click, fast retrigger (v7.21)
  (silent until first click unlocks audio)

To remove sounds entirely: delete the `Snd` block + toggle button,
or just leave the toggle off. To swap a clip: replace the file in
`assets/sounds/` and re-embed, or point `SOUND_CLIPS` at the path.


## v7.15 fix — slideshow visible in chat preview
The four sample backdrops now also ship as compressed embedded copies
inside `index.html`. External `assets/backdrops/sample-*.webp` paths
stay primary on the deployed site; when they can't load (chat or
single-file preview), the embedded copy shows instead of the walnut
fallback. Replace samples with your real photos as before — your own
photos load from `assets/` on the live site.

## v7.16 — completeness pass (resume, favicon, share cards, 404)
- **Résumé/CV download:** buttons in the hero and Contact. Drop your
  PDF in `assets/` and set
  `SITE.resume:"assets/Logan-Maelstrom-Resume.pdf"` (label editable via
  `SITE.resumeLabel`). Until then both show a dashed TODO slot — never
  a dead link. One page, your name in the filename.
- **Favicon:** `assets/logo.svg` wired as the browser-tab icon
  (+ `logo-black.png` touch icon, dark theme-color).
- **Share cards:** Open Graph + Twitter meta + canonical URL, so the
  link previews properly in messages/LinkedIn. TODO: `og:image`
  currently points at a generated sample backdrop — swap in your own
  photo's absolute URL in the `<head>` before sending it around.
- **404 page:** `404.html` in the zip root, matching design; GitHub
  Pages serves it automatically for bad links. Nothing to configure.

## Completeness checklist — every standard topic has a slot
Fill every TODO below and the portfolio is complete; nothing a
recruiter expects is missing. Optional rows: only add if real —
never pad (no larping).

| Standard topic | Where it lives | Your job |
|---|---|---|
| Name / role / first impression | Hero eyebrow, title, role, pitch, chips | Write role + pitch |
| Hero image | `SITE.heroImage` slot + caption | Import photo/render, caption honestly |
| Résumé / CV download | Hero + Contact buttons (`SITE.resume`) | Drop PDF in `assets/`, set path |
| About / summary | About paragraphs (4 prompts) | Your voice, honest calibration |
| Education | Facts (degree, school, class) + About | Confirm; add GPA/coursework only if strong |
| Skills / tools | Skills matrix, 6 AXIS cards + tags | Rename/rewrite; copy a card to add |
| Projects / case studies | Projects: problem → approach → decisions → build → results → lessons, specs, gallery, links | Fill each; delete unused slots |
| Experience (work/internship) | Roadmap milestones + Facts rows + About | Add a milestone/fact per role; copy blocks |
| Achievements / awards | Hero stat chips + Facts + Roadmap | Only real ones, with numbers |
| Certifications | Facts row (add one) — optional | Only if held |
| Publications / research | Project block or Facts row — optional | Only if real; link it |
| Leadership / community | About paragraph or Roadmap — optional | Only if real |
| Languages / citizenship / location | Chips + Facts (dual USA+Danish, Odense) | Confirm; add languages only if true |
| Timeline / trajectory | Roadmap coverflow, `current:true` live pulse | Chronological milestones |
| Testimonials / references | Optional — skip unless a real quote exists | Never invent |
| Contact | Email button + Contact section | Real email in `SITE.email` |
| Socials / proof links | `SITE.socials` pills + Contact buttons | Paste YouTube/LinkedIn URLs |
| Section imagery | `SITE.sections` backdrop photos / hero slideshow | Your selective photos |
| Browser tab identity | Favicon `assets/logo.svg` | Done |
| Link previews (SEO/share) | Meta description + OG/Twitter + canonical | Swap `og:image` to your photo |
| Bad-link handling | `404.html` | Done |
| Accessibility | Alt slots, ARIA, focus states, reduced-motion | Write real alt text (`heroAlt`, captions) |
| Print / portal PDF | Print stylesheet (Chrome → Save as PDF) | Check once before sending |

## Deploy (GitHub Pages)
1. Repo must be named exactly `Logan-Maelstrom.github.io`.
2. Unzip `portfolio-v7.22-deploy.zip`; upload `index.html`, `404.html`, `assets/`,
   `README.md` to the repo root; commit.
3. Settings → Pages → Deploy from a branch → `main` / root → Save.
4. ~1 minute later: https://logan-maelstrom.github.io is live.
5. Paste that URL into your GitHub profile URL field.

## Fill it in, brick by brick
- Open `index.html`, search `TODO`. Replace each prompt with your words.
- **Hero image:** blank selective-import slot — drop a photo in `assets/`,
  set `SITE.heroImage:"assets/your-photo.jpg"`.
- **Projects:** copy one block in `PROJECTS`, edit fields, drop photos in
  `assets/`, set `thumb:"assets/your-photo.jpg"`. Every project uses the
  same blank template until you import its image — First Light included.
  Set `status:"live"` when written; `"draft"` shows dashed.
- **Links:** EGR 304 block has `link:""` — paste your datasheet URL.
  Add YouTube/LinkedIn URLs in `SITE.socials` — pills + contact buttons activate automatically.
- **Email:** replace `TODO-your-email@example.com` in `SITE.email`.
- Keep it honest: label renders as renders, planned as planned.

## Logo, wireframe manipulators, hero wall
Logo is **background art, dead-centered** — your **raw original black
logo** (`assets/logo-black.png`, exact 9 teeth). Options in `SITE`:
- `logoStyle:"raw-black"` (current)
- `logoStyle:"moss"` — moss/metal piece over your exact mask
- `logoStyle:"custom"` + `logoCustom:"assets/your-other-logo.png"` —
  replace with any other logo file you drop in `assets/`
- `logoStyle:"none"` — remove the logo entirely
**Hero wall:** the walnut slat paneling is replaceable. Leave
`SITE.heroBackdrop:""` for built-in slats, or drop an image in
`assets/` and set `heroBackdrop:"assets/my-wall.jpg"` (optional
`heroBackdropPosition`). Same fade into slate + parallax; a missing
file safely keeps the slats.
Flanking the logo: original detailed wireframe manipulators (v7.21, see top).
**Hero text centered** experiment: `SITE.heroAlign:"center"`; flip to
`"left"` to revert.

## Project overlay + gallery (v7.12, rebuilt from scratch)
No native `<dialog>` (the gray scrollbar artifact source): fixed
overlay, card scrolls internally with native bars suppressed on every
engine, one golden custom thumb fading with the animation. Clicking a
gallery image expands it **beside** the project card in the same
system (card narrows, image docks right; on phones it docks below) —
prev/next, arrow keys, Esc closes image first, then the project.
Gallery is modular per project: `gallery:[["assets/x.jpg","Caption"]]`.

## Roadmap (was Path)
Coverflow disk of chronological milestones: drag the cards **or drag
the golden scrollbar** (click the track, or focus it and use arrow
keys) — release and it **fluidly snaps** (animated ease) to the
milestone nearest center; center card is largest, neighbours shrink,
rotate, dim and fade. Spacing is roomier so the center card never
clips its neighbours. The golden thumb shrinks as you add milestones.
Edit `SITE.timeline`: copy a `{date,title,text}` block to add one —
unlimited finished projects before the live one. Put `current:true`
on the milestone you're working on now: single pulsing green light,
auto-centered on load. Move/delete `current:true` anytime.

## Social pills — confirmed
GitHub is live gold. **YouTube and LinkedIn work the same way:**
paste the URL into `SITE.socials` and that pill automatically becomes
clickable gold with hover lift (and a Contact button appears).
Empty `url:""` = dashed TODO pill. Facts above stay static.

## Section backdrop photos (your selective images as gradients)
Each section opens with a gentle earthy gradient wash (v6.4 style,
softened a touch in v7.12 — no drifting bloom layer). Replace any
section's gradient with **your own photo**, which functions exactly
like the gradient — masked fade, dark overlay, readable text:

1. Drop your photo in `assets/`, e.g. `assets/skills-backdrop.jpg`.
2. In `SITE.sections`: `skills: { backdrop:"assets/skills-backdrop.jpg" }`
3. Optional: `backdropBlur` (px), `backdropOpacity` (0–1, default .5),
   `backdropPosition` (default `"center 30%"`).
4. Leave `backdrop:""` for the default gradient. Mix freely.

Defaults: About brass sand · Skills sage · Projects terracotta ·
Roadmap river-slate · Contact brass sand (About/Contact bookends).

## Add a section / tab (modular)
1. Copy a `<section>…</section>` block; new `id`, bump the single-digit
   number bubble, change the title.
2. Add a nav link in `<div class="nav-links">`.
3. Add a `#yourid::before` gradient rule beside the others, or give it
   a photo via `SITE.sections`.

## PDF for application portals
Chrome → Print → Save as PDF. Print stylesheet: clean light paper,
nav/buttons/draft slots/logo stripped automatically.

## Pre-send checklist
- [ ] Search `TODO` — zero results
- [ ] No dashed draft slots visible
- [ ] Every image captioned photo vs render
- [ ] Email + GitHub + YouTube/LinkedIn links work
- [ ] Checked on phone and desktop
- [ ] Datasheet link opens
- [ ] Résumé PDF downloads from hero + Contact
- [ ] Favicon shows; shared link preview looks right

## What changed in v7.12
1. **DH diagrams replace the goofy arms:** clean Denavit–Hartenberg
   diagrams flanking the centered logo, closer inward and larger —
   RRR (left) and SCARA (right), isometric XYZ frames {0}–{3},
   shaded 3D-effect links, joint cylinders, θ arcs, a/d dimension
   lines, and a mini DH parameter table (θ/d/a/α) on each.
   Background-subtle; hidden on small phones. Slate fade unchanged.
2. **Dual citizen:** hero chip, facts, pitch/contact slots and meta
   now say dual USA + Danish citizen. All text stays editable in
   the `SITE` data block.
3. **Facts vs links solved:** facts are static rows; links are
   clearly interactive brass pills under them (↗ affordance, hover
   lift). Data-driven via `SITE.socials` — fill `url` to activate
   YouTube/LinkedIn pills (dashed TODO pill until then); contact
   buttons derive from the same list. GitHub pill is live.
4. **Gray scrollbar artifact killed:** the project sheet's native
   scrollbar is hidden entirely (`scrollbar-width:none` +
   `::-webkit-scrollbar{display:none}`), page scroll locks while
   the sheet is open, and the only bar is the golden custom thumb
   that fades with the sheet animation — no appear/hang jank.
5. **Gallery modular everywhere:** every project takes
   `gallery:[["assets/photo.jpg","Caption"], …]` — hover grows the
   image with an expand chip, click (or Enter) opens a fluid
   lightbox over the sheet with prev/next, arrow keys, Esc.
   Empty `gallery:[]` shows a dashed TODO slot in the sheet.

## v7.12 changes
- **Live FK manipulators:** RRR (left) and SCARA (right) joints rotate
  toward cursor targets with smooth lerp; links recompute via forward
  kinematics and isometric projection (real fake-3D, not a tilt).
  DH tables under each diagram update θ/d values live as arms move.
- **Logo a tiny bit larger** (640→680px); manipulators spread by the
  same half-growth so the logo-to-manipulator gap is unchanged.
- **Roadmap coverflow:** full-width disk-rotation carousel — drag or
  scroll, release snaps the nearest milestone to center; center card
  largest, neighbors shrink/rotate/dim/fade toward the edges.
  Add unlimited past milestones before the current one by copying a
  block in `SITE.timeline`; move `current:true` to toggle the live one.
- **Live milestone:** single pulsing green light, top-left, no "NOW"
  text — same single circle as every other milestone.
- **Adaptive scrollbar:** Roadmap thumb shrinks as milestones are
  added (thumb width = visible fraction), like the project overlay's
  golden thumb. Native gray scrollbars stay suppressed everywhere.

## v7.12 notes
- Built from v7.9 (exact manipulator look, bigger: 560px) + Roadmap Goldilocks from v8 (fade sooner 16%/84%, boxes 362px, gap 28px).
- Rotational (R, bolted disc) vs prismatic (P, SCARA rail/slider/shaft, d₃ ↕) discernment added.
- Very subtle cursor hover tilt/parallax only; no IK/canvas arms.

## v7.14 change (only this)
- **Wood paneling fade is purely vertical.** The walnut slat wall now
  dissolves downward into the dark slate across the full width at the
  same rate everywhere (180deg mask, same stops as the replaceable
  `heroBackdrop` image). Removed the old diagonal mask that faded the
  left side out and the right-side radial blooms; the warm top sheen
  now varies only vertically, and the soft leaf-shadow light play is
  mirrored left/right so nothing skews the wall to one side.
  Everything else is byte-identical to v7.12.

## Hero backdrop slideshow (v7.15)
The homepage backdrop can be a slideshow of your carefully selected
photos instead of the walnut paneling. `SITE.heroSlides` lists image
paths; each holds `heroSlideSeconds` (default 6.5s), then crossfades
over `heroSlideFadeSeconds` (default 1.6s), with the same purely
vertical fade into slate gray + parallax. Logo and wireframe manipulators
stay in front. Pauses offscreen; reduced-motion shows the first
photo still. The four `assets/backdrops/sample-*.webp` files are
**generated robotics stock samples** — replace them with your real
photos (drop files in `assets/backdrops/`, list paths in
`heroSlides`). Set `heroSlides: []` to return to the walnut slats
(or the single `heroBackdrop` image). Missing files are skipped.

Roadmap on mobile: finger-drag now uses native touch scrolling with
fluid snap on release (golden scrollbar drag unchanged).


v7.18: custom synth sounds reworked lighter, more rigid and quieter; master gain lowered. v7.19: section renamed to "Projects" everywhere; Roadmap/nav use the recording-2 hover click, Roadmap triggered at box-center crossing.

## v7.21 changes
- Manipulators redrawn from scratch: detailed wireframe articulated arm (left) + SCARA with prismatic shaft (right), facing inward, no labels, no floating cylinders.
- Tabs shortened everywhere: About / Experience / Projects / Roadmap / Contact (nav and headings identical).
- Mac/Safari clip fix: embedded sounds decode manually (no fetch of data URIs), callback decode, cached buffers.
- Fast retrigger: Roadmap tick and Experience hover click play per crossing/card at user speed, overlapping, no throttle. Experience hover uses the same hover-click as nav/Roadmap.

## Tweakability config map (everything editable)
All in the SITE data block at the top of the script in index.html:
- Identity/copy: brandHTML, eyebrow, titleHTML, role, pitch, chips, aboutTitle, about[], facts[], socials[]
- Hero: heroSlides[] + timing/fade/position, heroBackdrop, heroImage, heroAlign, logoStyle/logoCustom
- Sections: sections.<id>.backdrop (+blur/opacity/position)
- Experience: SKILLS array; Projects: PROJECTS array (case-study fields + gallery); Roadmap: ROADMAP array (current flag)
- Resume: SITE.resume path + resumeLabel
- Sounds: SITE.sounds {enabled, masterVolume, clips{name:{enabled,file,volume}}, events{action:clip}, synth{name:{enabled,volume}}}
- Contact/email/socials derive from SITE.socials
