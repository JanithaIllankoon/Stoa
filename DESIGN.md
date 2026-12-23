# Stoa

*A design guide for flat, bold, sharp interfaces built on white space and restraint.*

Read this whole file before building or restyling any screen (web, mobile web, desktop, Android or iOS). It describes one house style. Follow it unless the user asks for something different in their own message. Section 11 lists the golden rules: they win over everything else here.

The style works for light and dark themes, phone apps, desktop consoles and websites. There is no fixed palette. Each product picks its own colours (section 3). The look comes from the rules, not from any particular colour.

---

## 1. The core idea

**Clean, evenly spaced, flat and bold. Sharp corners. White space instead of containers.**

Content sits straight on the page, grouped by space, alignment and bold headings. Use sharp corners and solid fills throughout the UI, with fully rounded pills for status labels. Keep existing logos intact, including any glow in the artwork. One accent colour guides the eye. Bold type does the heavy lifting. Animations and transitions are welcome.

If a screen could pass as a generic SaaS template (a grid of rounded white cards on a grey page, soft shadows, a gradient button, glassy blur, emoji in headings), it is wrong.

---

## 2. Hard rules (never break these)

1. **0px corners by default.** Keep buttons, inputs, chips and initials avatars square. Status labels are the exception. Always use equal-sized, fully rounded solid pills with a leading circular dot and visible text (section 6.3). Avoid a global radius reset that would flatten them.
2. **Solid colour only.** Every surface, button, badge and icon tile is one flat colour. No gradients, glassy blur (`backdrop-filter`), semi-transparent panels or textures. Exceptions include existing logos (section 7), the dimmed backdrop behind a dialog and photos of real things (section 7.2).
3. **Keep existing logos intact.** Never redraw or replace a logo to satisfy the UI rules. Keep effects built into the asset. Remove any added glow from the surrounding UI. Avoid shadows, glow rings and halos on UI elements. An `inset` box-shadow is allowed only as a solid edge bar (section 6.4).
4. **White space, not containers.** Don't put content in cards, boxes or panels. Separate sections and groups with space, alignment and headings (section 5.1). Never draw a border around a group of content. Hairline `1px` lines are only for table rows, a header underline, or a divider in a sidebar. When panels side by side are hard to tell apart with space alone, put one black line between them (section 5.1.1).
5. **Text buttons are either solid or outlined, never both** (section 6.1). Small icon buttons such as close, back and info are plain icons with no fill (section 6.1.1).
6. **Button text stays on one line, and all buttons in the same window, panel or side match**: same height, same gap, and rows that fill the same width (section 6.1).
7. **Title Case** for headings, labels, buttons, tabs, badges and navigation (section 4.1).
8. **One accent colour per product**, plus neutrals, plus status colours (ok, warn, error). Green and amber are only for status. Red is for errors and for actions that delete or risk something (section 3.1).
9. **Even spacing.** Use a small set of spacing values and repeat them. The same kind of gap is the same size everywhere on the screen, including the gap between buttons.
10. **Hide every scrollbar**, including the main page scrollbar of a website, sidebars, tables, dialogs and any other scrolling area, in every browser. Scrolling still works by wheel, trackpad, touch and keyboard.
    ```css
    html, body, * { scrollbar-width: none; -ms-overflow-style: none; }
    html::-webkit-scrollbar, body::-webkit-scrollbar, *::-webkit-scrollbar { display: none; width: 0; height: 0; }
    ```
    Never use `overflow: hidden` to hide a scrollbar: it stops scrolling. If people might not realise an area scrolls sideways, let the next item peek in at the edge.
11. **Tabular numbers** for anything that counts, times, scores or IDs: `font-variant-numeric: tabular-nums`.
12. **No emoji in the UI.** Use drawn line icons (section 7).
13. **Visible focus**: a solid 2–3px outline in the accent or ink colour on `:focus-visible`. Never remove it. (This is for keyboard users and is the one place an outline appears on a solid element.)
14. **Animations and transitions are welcome.** When `prefers-reduced-motion: reduce` is active, skip both and show the final state immediately.

---

## 3. Colour

No fixed palette. Pick a light or dark theme and one accent that suits the product, then fill these roles:

| Role | Purpose | How to choose it |
|---|---|---|
| `--bg` | The page | White on light themes; a near-black (around `#151515`) on dark themes |
| `--card` | Rare: dialogs, table header row, the one focus block (section 5.1) | A small step away from `--bg`: a cool or neutral light grey, or a lighter charcoal |
| `--control` | Buttons, inputs, chips | A small step away from `--bg`, so controls read as solid blocks on the open page |
| `--hover` | Hover fill | One more step darker (light theme) or lighter (dark theme) than `--control` |
| `--ink` / `--text` | Main text | A tinted near-black (navy, charcoal) on light; a warm off-white on dark. Pure black or white only for a deliberately black-and-white product |
| `--muted` | Secondary text | The ink colour pulled toward grey; must still pass 4.5:1 contrast on `--bg` |
| `--line` | Hairlines only | Slightly darker than `--card` |
| `--divider` | Lines between panels (section 5.1.1) | Black or the near-black ink on light themes; a clearly visible light grey on dark themes |
| `--accent` | The one accent | A strong, saturated colour. A lighter tint of it may be used as a second "soft" accent |
| `--wash` | Pale accent fill | A very pale version of the accent, for the selected tab or option, ordinary messages (section 6.10), and a focus block when one is needed |
| `--ok` / `--warn` / `--error` | Status | Deep, readable green, amber and red, each with a pale wash for a message and a text shade that reads on that wash |

Rules:
- Reserve the UI accent for the primary action, the selected state and the key number. Existing logos and wordmarks keep their original colours.
- Green and amber appear only where a status is shown. Red also marks risky actions (section 3.1).
- Text on a wash uses the strong version of the same colour.
- A large solid block of ink (a dark sidebar, a full-width dark band, a dark half of a split screen) is a good way to create hierarchy. Use it once per screen at most.
- Check contrast: body text 4.5:1, large headings and icons 3:1.

### 3.1 Using red

Red means "stop and look". It has two jobs: something is wrong, or this action can lose or expose something. Because it's rare, people notice it.

Use red for:
- **Actions that delete, reset or remove**: "Delete Script", "Reset Settings", "Forget PC". Solid red fill with white text.
- **Actions that skip a safety step**: "Start Anyway" when a protection is off.
- **The dialog that confirms a risky action** (section 6.11): a red title and a 4px red bar along its top edge.
- **Error messages** (section 6.10): something failed, or a setting can't work, such as a shortcut another app already uses. The whole message is red, including its main button.
- **Bad states**: the "Off" or "Error" status pill, and the text of a failed step.

Rules:
- Say what the red action does. "Delete Script", never "OK" or "Yes". Colour is never the only sign.
- Don't use red for "Cancel", "Close", "Sign Out", required fields, sale prices, counts or decoration.
- A plain delete icon in a toolbar is a red icon with no fill, and fills solid red on hover.
- If the brand colour is red, use ink as the accent on screens that have risky actions, so the two can't be confused.
- Use three shades: a deep red for fills with white text, a pale wash for message backgrounds, and a text red. On dark themes the wash turns dark and the text turns light, because the deep red can't be read on a near-black page. These values pass 4.5:1, and suit most palettes:

| | Fill (White Text) | Fill On Hover | Wash | Text On Page Or Wash |
|---|---|---|---|---|
| Light | `#b32632` | `#941c27` | `#ffeaec` | `#9f1728` |
| Dark | `#b32632` | `#941c27` | `#4e1f29` | `#ffbac2` |

---

## 4. Typography

- **Body font**: DM Sans first, then `Segoe UI`, `Inter`, `system-ui`. 15–16px, line height 1.45–1.5.
- **Display font** (headings, big numbers): bold. Either the body font at weight 600–700 (calmer) or a heavy grotesk at 800–900 such as Archivo Black or Arial Black (louder). Choose per product.
- **Tight tracking on big type**: headings use negative letter spacing, around `-0.025em` for 600 weight and `-0.04em` to `-0.065em` for black weights. Line height 0.95–1.2.
- **Fluid sizes** with `clamp()`: h1 `clamp(43px, 7.4vw, 82px)` for posters, about 39–46px for app pages; h2 `clamp(22px, 3vw, 30px)`.
- **No eyebrows.** Don't put a small label above a heading: no "02 / Pricing Plans", no "Features", no "Why Us", no numbered section tags, no tiny uppercase, spaced-out or monospace captions. These are also called kickers or overlines, and they are a common tell of AI-made pages. The heading says what the section is on its own; if it can't, rewrite the heading.
- **No decorative uppercase.** Don't set text in ALL CAPS with wide letter spacing anywhere, table headers included. Use bold Title Case instead.
- Labels that do a job stay: form field labels, table column headers, the label of a stat, a label in a detail list. They sit next to or under what they name, in plain bold or muted text.
- **Monospace** (`ui-monospace, Cascadia Mono, Consolas`) for IDs, hashes, IP addresses, codes. Slightly smaller (13–14px) and muted when secondary.
- **Muted secondary text** at 13–14px sits right under a title.
- Use `text-wrap: balance` on headings.
- Metadata lines use a separator with spaces: `Order #1048 / Express / Placed At 09:42 UTC` or `Today · Route 2`.

### 4.1 Title Case

Capitalise The First Letter Of Every Word, small words included, in:
- headings and page titles ("Choose Your Workspace", "Evidence Timeline")
- buttons ("Save Changes", "Send Invite", "Can't Find It? Search All Files")
- tabs, navigation items, badges, chips and tags ("Alert Queue", "In Progress", "No Active Alerts")
- field labels and subtitles ("Track Every Order From Start To Finish")
- dialog and pop-up titles

Plain sentence case is kept only for running sentences that explain something: paragraph text, the body of an info pop-up, help text under a field, error explanations. Type the words in Title Case in the source; don't rely on `text-transform: capitalize`, which gets words like "can't" and IDs wrong.

Units, abbreviations, codes and IDs keep their normal form inside Title Case text: "< 15 min", "40 kg", "3 hrs", "ETA", "LTL", "20′/40′", "iOS", "emp-0042". Write "Average Wait: 12 min", not "12 Min".

Title Case is for interface text only. Data keeps the case it was entered in: complaints, notes, names, addresses, product descriptions, messages and any other content a person or system typed. Write "Shortness of breath" or "shortness of breath" as recorded, never "Shortness Of Breath"; "58 years · Male", not "58 Years · Male".

### 4.2 Highlighting words in a heading

Many agents split a hero headline into a bold first line and a second line in italics, a serif font, a gradient or a lighter weight ("Ship Freight / *without the guesswork*"). Don't. The whole heading keeps one font, one weight and one style.

To make a few words stand out, use one of these two, and nothing else:

1. **Marker line**: a thick, slightly tilted solid bar under the words, like a highlighter stroke in a comic. It's one solid colour (the accent or its wash), sharp corners, and sits just under the words, touching the bottom of the letters.
   ```css
   .mark { position: relative; z-index: 0; white-space: nowrap; }
   .mark::after {
     content: ""; position: absolute; z-index: -1;
     left: -0.06em; right: -0.06em; bottom: 0.04em; height: 0.3em;
     background: var(--accent);
     transform: rotate(-1.2deg) skewX(-10deg);
   }
   ```
   If the accent is too dark to read text over, use `--wash` for the bar, or move it fully under the baseline (`bottom: -0.12em; height: 0.16em`).
2. **Colour only**: set the words in the accent colour. Same font, weight, size and style as the rest of the heading.

Rules:
- Highlight at most one short phrase (1–4 words), and only in the main hero heading of a page. Other headings stay plain.
- Never italics, a second font, gradient text, outlined text, a lighter or heavier weight, a text shadow, or a different size for the highlighted words.
- The marker bar may grow in from left to right (0.4s) when the heading appears, but it never loops.

---

## 5. Spacing and layout

- **Even spacing scale**: pick a few values and use only those, for example 4, 8, 16, 24, 40, 64, 96px. Siblings of the same kind always get the same gap.
- **Page width**: content max 1000px for reading and logging apps, up to about 1840px for data consoles.
- **Gutter**: `clamp(16px, 3vw, 28px)` on mobile, wider on desktop.
- Use CSS grid with fixed column templates so things line up down the page (for example every bar chart row starts and ends in the same place, using `subgrid`).
- Edges line up: the left edge of headings, text and buttons in one column is the same line.
- Long text breaks with `overflow-wrap: anywhere`, so nothing overflows on a phone.

### 5.1 White space instead of containers

Content sits directly on the page. Space does the job that cards, boxes and panels do in most templates.

How to group without containers:
- **Proximity**: items that belong together sit close; groups sit far apart. Space between groups must be clearly bigger than space inside a group, at least 2–3 times. A good ladder: 4–8px between a label and its value, 16–24px between items in a group, 40–64px between groups, 64–96px between page sections (about two thirds of that on phones).
- **One left edge**: everything in a column starts on the same line. Alignment is what makes a box unnecessary.
- **Headings as dividers**: a bold heading, with nothing above it, opens each section. The space above a heading is about twice the space below it, so the heading belongs to what follows.
- **Type weight and size** carry the hierarchy: bold for names and values, muted for labels and meta, big for the one number that matters.
- **Columns**: on desktop, put related groups side by side in a grid with a wide gap (40px+) instead of boxing each one.
- **Hairlines** (1px `--line`) only where a long list or table needs row separation. Never around a group. Panels that run together get a stronger line (section 5.1.1).

What may still have a solid fill:
- Controls: buttons, inputs, chips, badges, the options of a collapsing list.
- Page regions that run edge to edge: a sidebar, a top bar, a bottom tab bar, one half of a split screen, a full-width illustration band. These are parts of the page, not boxes on it.
- Dialogs, bottom sheets and tooltips.
- Messages that appear when something happens (section 6.10).
- A table's header row.
- **At most one focus block per screen** for the thing that needs attention right now (the current step of a journey, an active alert). Use it only if space and type can't make it stand out enough on their own.

If you're about to wrap something in a box, first try more space above and below it, a bigger heading, or moving it to its own column.

### 5.1.1 Lines between panels

White space comes first. But in a dense app window, such as a list, an editor and a controls panel side by side, there may not be enough room for space to show where one panel ends and the next begins. Then draw a line.

- **When**: two panels share the same page colour, do different jobs, and still run together after you've tried a wider gap. If one of them already has its own solid fill, like an ink sidebar, the change of colour is the divider and no line is needed.
- **How**: one straight `1px` solid line in `--divider`: black or near-black on light themes, light grey on dark themes, where black would disappear. No shadow, no gradient, no dashes.
- **Full length**: it runs the whole height of the panels (or the whole width, for one above the other) and touches the window edges or another divider. It never floats or stops short.
- **One line per boundary**: put it on one panel only, so two borders never sit side by side. Never close it into a box around a panel.
- Keep equal padding on both sides of the line, 16–24px, so content never touches it.
- Use the same thickness and colour for every panel divider on the screen. If panel headers have a line under them, give the headers one height so those lines meet across the panels.
- When panels stack on a narrow screen, the vertical line becomes a horizontal one between them.
- Inside a panel, go back to white space and headings.

```css
.panel { padding-inline: 20px; }
.panel + .panel { border-left: 1px solid var(--divider); }
@media (max-width: 899px) {
  .panel + .panel { border-left: 0; border-top: 1px solid var(--divider); }
}
```

### 5.2 Mobile layout

- Top bar: original logo on the left, with the product name if needed, and plain icon buttons on the right (language, help).
- Identity strip under it: who is using the app, their role in muted text, then square action blocks.
- Status line: a status pill ("No Active Alerts") on the left and its action on the right. Keep the pill even when the row becomes a full-width alert band.
- Main content follows a **vertical spine**: a thin coloured line down the left with square nodes for each step. The content of each step sits on the page beside its node, with no box. The current step gets a solid accent node, a bigger heading and its actions; past steps are solid squares; future steps are pale squares with muted text. The current step may be the screen's one focus block (5.1) if it still doesn't stand out.
- Lists inside a step (people, places, items) are plain rows separated by space or a hairline, not white boxes.
- Primary action is a **full-width solid button** near the thumb. Secondary actions sit in a row of **equal width** blocks under it.
- **Bottom tab bar**: equal width tabs, icon over label, the current tab gets a washed fill and a 3px accent bar on its top edge.
- Touch targets at least 44px tall.

### 5.3 Desktop layout

- **Solid ink sidebar** about 240px wide: logo at top, then nav items 52px tall; the current item is inverted (white block, ink text) with a count on the right. The signed-in user (square initials avatar, name, role) and "Sign Out" sit at the bottom.
- Main column: a thin top line with the back link on the left and date / timezone on the right, then a 1px rule.
- Big heading with status pills inline next to it, then a muted metadata line.
- **Two-column split** for detail pages: evidence on the left (about 62%), the decision on the right, separated by a wide gap (40px+), both on the open page. Explanations like "Why This Alert Fired" are a heading and a sentence, not a grey box.
- Tables: header row on a solid `--card` fill with bold Title Case column names, rows separated by 1px lines, row hover is a very light solid fill. No zebra stripes, no box around the table.
- Detail lists (`dl`): muted label on the left, bold value on the right.

### 5.4 Websites and landing pages

- No card grids. Features, steps and benefits are columns of heading + sentence on the open page, or alternating full-width rows of text and illustration.
- Sections are separated by large space (64–96px), and now and then by a full-width solid colour band that runs edge to edge.
- Big numbers and short claims stand alone with lots of space around them.

### 5.5 Split screen (sign-in, welcome, empty states)

- Left half: solid ink block with the logo top-left, one large flat illustration in the middle.
- Right half: plain page colour, a huge bold heading, one muted sentence, then the form or the single action.
- On mobile the illustration half collapses to a short band on top, or disappears.

---

## 6. Components

### 6.1 Buttons

**Two styles only for buttons with text. Pick one per button:**
- **Solid**: a solid fill (accent, ink or `--control`) with no outline or border.
- **Outline**: a bold 2–3px solid outline in the accent or ink colour with a transparent fill. The text is the same colour as the outline.

Never put an outline on a solid button, never use a thin 1px outline, and never use a tinted or semi-transparent fill.

Shape and size:
- 0px corners, one fixed height per window or panel (44px, or 48px), `padding: 0 16–24px`, bold text (600–700), Title Case.
- **Primary**: solid accent or ink with white text, often full width, can end with an arrow icon ("Save Decision →").
- **Secondary**: solid `--control` with ink text, or the outline style.
- **Risky**: solid red with white text (section 3.1).
- **Text link**: accent coloured, bold, underlined on hover. Only for low-weight actions like "View All".
- Hover changes the solid fill one step (outline buttons fill solid on hover); active nudges down 1px (`transform: translateY(1px)`).
- Disabled: solid grey fill with muted text.

**One line, always.** Button text must never wrap to a second line and must never be cut off with "…".
- Set `white-space: nowrap` on every button.
- If a label doesn't fit, fix the label: shorten it to the verb and object ("Search Files" instead of "Can't Find It? Search All Files"), move the extra words into a sentence near the button or into an info pop-up, or stack the group vertically.
- Don't shrink the font to make it fit.
- Check every button at 375px wide, and in every language the app supports.

**Same size, same gap, across the whole side.** Look at every button in one window, dialog, sidebar or side panel together, not one row at a time.
- **Same height**: every text button in that window or side has the same height. Only its one main action ("Start", "Save") may be taller, 48px beside 44px, and it takes a full-width line of its own. Sidebar navigation items (section 5.3) are their own set and match each other.
- **Same outer edges**: every row of buttons fills the full width of its panel, so all rows start and end on the same two lines.
- **Equal columns**: buttons in a row share that width equally. Rows with the same number of buttons therefore match exactly. A row of three may have narrower buttons than a row of two, but never different widths inside one row. Don't size a button to its own text.
- **Navigation boxes and steps too**: every box in a top bar, tab row or row of steps has the same fixed width and height, whatever its label says. Size them all to fit the longest label. If lines join the boxes, the lines are all the same length.
- **Same gap**: 8px between buttons side by side and 8px between stacked rows. Pick one value for the product and never mix. Leave 24px between a set of buttons and the content above it.
- Stacked buttons are all full width.
- An icon-only button that ends a row ("New", "Import", then a backup icon) is a square as wide as the row is tall; the text buttons share the rest equally.
- An input beside a button has the same height as the button.
- Hiding a button, or adding a third, must not leave a hole: the others grow or shrink to fill the row. A grid with automatic columns does this on its own:
  ```css
  .actions { display: grid; grid-auto-flow: column; grid-auto-columns: minmax(0, 1fr); gap: 8px; }
  .actions > button { height: 44px; padding-inline: 8px; white-space: nowrap; }
  ```
- If the longest label won't fit in an equal column, shorten the labels or stack the buttons; don't make one button wider than the others.
- Segmented choices (Reviewed / Dismissed) are equal width blocks side by side; the chosen one fills solid.

### 6.1.1 Icon buttons and toolbars
- **Close, back, more, info and similar icons are plain**: just the line icon in ink or accent, with no tile, circle or fill behind it. Hover changes the icon colour. Keep a 44px square touch area around the icon, and an `aria-label`.
- **Toolbar tools** (formatting, playback) are the exception: each icon sits on a 44px square `--control` tile so it reads as a tool. Put a short label (12px, one word) under each one, so nobody has to guess. Every tool takes the same width, and the labels hide when there's no room.
- An info or close icon in the same row as the tools stays plain.

### 6.2 Inputs
- Solid filled background (`--control`), no border box, 44–48px tall.
- Optional 2px solid bottom bar in grey; on focus the field turns to the page colour with a 2px ink outline (the focus rule).
- Label above the field in bold 14px, Title Case.

### 6.3 Status pills, badges and chips

**Every status label is a pill.** This includes status bars, badges and tags that report a state or severity, such as "Online", "In Progress", "Pending", "Reviewed" or "High". Use the same treatment in tables, lists, headings and mobile layouts.

- Give both ends a full semicircle (`border-radius: 9999px`). Use one **opaque, solid fill** for every state, including neutral and pending states. No border, outline, shadow, gradient or transparent background.
- Put a small solid circle before a bold, single-line Title Case label. Both must contrast with the fill. Never show a status as plain text, a lone dot or a coloured edge.
- Use one shared width and height per group or column. Size the group for its longest translated label, including the dot and padding. Keep the dimensions steady when the state changes. If space is tight, move the pill onto its own line.

For example, set `--status-width` on the list or table and choose a readable fill and foreground for each state.

```html
<span class="status" data-state="online">Online</span>
<span class="status" data-state="pending">Pending</span>
<span class="status" data-state="offline">Offline</span>
```

```css
.status {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5em;
  box-sizing: border-box;
  inline-size: var(--status-width, 9rem);
  block-size: 2rem;
  flex-shrink: 0;
  padding-inline: 0.75rem;
  border: 0;
  border-radius: 9999px;
  background: #414956;
  color: #fff;
  font-size: 0.8125rem;
  font-weight: 700;
  white-space: nowrap;
}
.status::before {
  content: "";
  inline-size: 0.55em;
  block-size: 0.55em;
  flex: none;
  border-radius: 50%;
  background: currentColor;
}
.status[data-state="online"] { background: #107047; }
.status[data-state="pending"] { background: #965300; }
.status[data-state="offline"] { background: #b32632; }
```

**Other badges and chips** such as counts, categories and filter controls stay rectangular with 0px corners. Use 12–13px bold Title Case text, 5px by 11px padding and either button style from section 6.1. Match sizes within a group.

### 6.4 Row and tab edges
A row may have a 4px solid left edge in the status colour as an extra cue alongside its status pill. Use a border or an inset shadow with zero blur. Tabs use a 3px bar on the bottom (or top) of the current one.

### 6.5 Timelines and spines
Use a 2px vertical line with 12px square nodes to mark steps. Show any outcome in a status pill beside the step. Rows beside the line are fixed-column grids. Mobile journeys use the bigger spine described in 5.2.

### 6.6 Stats and scores
- No tile boxes: each stat stands on the open page. A huge number in the display font and accent colour, with its label in plain muted text right under it.
- Score colours come from tiers set by a data attribute: `[data-tier=low|mid|high] { --tier: ... }`, and children read `var(--tier)`.
- Values that don't count (N/A) switch to the muted colour.
- Stats in a row sit in equal-width columns with a wide gap.

### 6.7 Info icons and pop-ups (for information dense screens)

When a screen has a lot to say, keep the main view short and put the extra detail one tap away.

- Show only what's needed to act: the status, the key number, the main action.
- Put explanations, definitions, technical details, "why is this here", and secondary data behind a small **info button** placed right next to the thing it explains (a row, a heading, a field, a badge).
- The info button is a plain accent coloured `?` or `i` line icon with no fill (section 6.1.1), with an `aria-label` that names what it explains ("About Order #1048").
- **Desktop**: a short note (one or two lines) can show on hover and keyboard focus as a solid tooltip block (ink fill, page-colour text, 0px corners, no shadow). Anything longer opens on click.
- **Mobile**: tap opens a pop-up: a native `<dialog>` that rises from the bottom as a sheet on phones and sits centred on wider screens (`margin: auto auto 0`, then `margin: auto` from 768px), max height 85dvh, scrolls inside.
- The pop-up is a solid block: a Title Case heading matching the button's label, a plain close icon top-right, then the content in plain sentences, lists or a small detail table. Escape and the close button both close it; page scroll is locked while it's open.
- Never hide anything the user needs to complete the main task behind an info button.

### 6.8 Empty and placeholder art
Never leave a blank grey box. Draw a simple themed placeholder with solid shapes (for example, a film-strip frame for a missing poster, with the title as a faint watermark in a slightly lighter solid colour).

### 6.9 Collapsing lists

When someone picks one option and rarely changes it, don't keep the whole list open. Show only the chosen option, and open the rest when it's clicked.

- **Use it for** a choice of three or more options with an icon or a longer name, such as "Scrolling Mode". For two or three short options use segmented buttons (section 6.1), which show everything at once.
- **Closed**: one full-width row, 44px tall, with the icon, the name in bold and a down chevron on the right. It uses the selected look (`--wash` fill, accent text), so the current choice is always readable.
- **Open**: all options as rows of the same size, 4px apart. The chosen one keeps its selected look, and a tick replaces the chevron. The list pushes the content under it down; it doesn't float over it.
- Picking an option closes the list. So does clicking outside it, or clicking the chosen option again.
- Rows slide open and shut in about 0.24s by height and opacity. With reduced motion they switch at once.
- Build it from real radio buttons in a `fieldset`, so arrow keys and screen readers work. Moving with the arrow keys changes the choice without opening or closing the list.
- Start closed. Never collapse the main action, an error, or anything needed to finish the task.
- The heading stays visible above the list, with an info icon beside it if the options need explaining.

```html
<fieldset class="choices collapsed" aria-labelledby="mode-title">
  <label class="choice"><input type="radio" name="mode" checked><b>Fixed Speed</b><span class="end" aria-hidden="true"></span></label>
  <label class="choice"><input type="radio" name="mode"><b>Voice Pace</b><span class="end" aria-hidden="true"></span></label>
</fieldset>
```

```css
.choices { display: grid; margin: 0; padding: 0; border: 0; }
.choice {
  position: relative; display: flex; align-items: center; gap: 12px;
  height: 44px; padding: 0 12px; overflow: hidden; cursor: pointer;
  background: var(--control);
  transition: height .24s ease, margin-top .24s ease, opacity .2s ease;
}
.choice + .choice { margin-top: 4px; }
.choice input { position: absolute; inset: 0; margin: 0; opacity: 0; cursor: pointer; }
.choice .end { margin-left: auto; } /* holds the chevron when closed, the tick when open */
.choice:has(:checked) { background: var(--wash); color: var(--accent); }
.choice:has(:focus-visible) { outline: 2px solid var(--accent); outline-offset: 2px; }
.choices.collapsed .choice { margin-top: 0; }
.choices.collapsed .choice:not(:has(:checked)) { height: 0; opacity: 0; pointer-events: none; }
```

```js
const list = document.querySelector(".choices");
let byArrow = false; // arrow keys also fire a click on radios; they shouldn't open or close the list
list.addEventListener("keydown", (e) => (byArrow = e.key.startsWith("Arrow")));
list.querySelectorAll("input").forEach((input) => input.addEventListener("click", () => {
  if (byArrow) byArrow = false;
  else list.classList.toggle("collapsed");
}));
document.addEventListener("click", (e) => {
  if (!list.contains(e.target)) list.classList.add("collapsed");
});
```

### 6.10 Messages

A message tells people something just happened or needs fixing. It appears in the panel it's about.

- A solid pale block, full panel width, 12px padding, no border: `--wash` for information, the amber wash for a warning, the red wash for an error.
- The text comes first, on its own full-width line. The buttons go on a new line under it and fill the width: one button takes the whole line, two share it equally.
- Offer the fix, not just the problem: "Change Hotkey", "Open Camera Settings", "Try Again".
- In an error message the main button is solid red with white text, and the second one is solid page colour with red text.
- Messages stack 8px apart. One that closes by itself shows a 3px bar running out along its bottom edge, and waits while the pointer or keyboard focus is on it. Errors stay until they're fixed or closed.

### 6.11 Dialogs

- Title, one or two plain sentences, then the buttons in one row of equal columns that fills the dialog, 24px below the text. On phones they stack at full width.
- Order: "Cancel" first, the other choice in the middle, the main action last.
- **Risky dialogs** have a red title and a 4px solid red bar along the top edge. The button that deletes or risks something is red.
- When a safe way forward exists, it's the main action in the accent colour, and the risky one is the red choice beside it: "Cancel", "Start Anyway", "Turn On And Start".
- Keyboard focus starts on "Cancel", so pressing Enter by accident never does damage. Escape cancels.

### 6.12 Setup steps

When a feature needs something installed or turned on first, show the steps in the place where the feature will be.

- Numbered steps, each with a bold name, one sentence, and the button or link that does it. A finished step gets a green tick.
- Check progress automatically, so nobody has to press "Refresh".
- Hide the feature's own controls, examples and inputs until every step is done. Never show controls that can't work yet.

---

## 7. Icons and illustration

**Preserve the original logo.** Check the project and user-supplied assets first. Reuse the existing logo or logo component at its original proportions. Keep its colours, shape, lettering, gradients, glow and other built-in effects, even when they differ from the UI style. Never simplify it into a plain SVG, substitute a generic icon, recolour it or crop it into a square unless the user explicitly requests a logo change.

If the glow comes from a page style such as `filter: drop-shadow(...)` on the logo wrapper, remove that style only. Leave the logo file and its internal effects alone. If the glow is part of the artwork, keep it.

- **Icons**: thin line icons, 20px, `stroke-width: 1.8`, `stroke-linecap: square`, `stroke-linejoin: miter`, colour `currentColor`. Square ends match the square corners.
- **New logo mark**: only when a logo is needed and none exists, use a square tile with a simple symbol and the brand name in the body font.
- **Illustrations**: flat geometric scenes made of solid rectangles and circles, using only the product's palette (2–4 tones), no outlines, no gradients, no textures, no faces. Examples: a vehicle in front of a building, a code window with a tick, a bar chart under a magnifier with one accent bar.
- Illustrations sit on a solid colour band that runs edge to edge, or fill half of a split screen. Never in a small boxed card.

### 7.1 Making new icons and artwork

Use the product's palette for new artwork. The tool choices and checks below apply only to artwork you create. Existing logos are exempt.

**Where artwork is needed:** the welcome or sign-in screen, empty states, missing images, category or rating icons, and the illustration band on a landing page. Don't add art just to fill space.

**Pick the tool in this order:**

1. **SVG you write yourself** for anything geometric: icons, new logo marks, simple scenes, charts, placeholders. This is the default.
   - Write it inline or as a small `.svg` file with a `viewBox` and no fixed width or height.
   - Colour it with the palette: `fill="currentColor"` or `fill="var(--accent)"` / `var(--ink)` / `var(--wash)`, so it follows the theme. If the SVG must stand alone (an `<img>` or a file), use the exact hex values of the palette.
   - Only solid fills: no gradients, filters, blur, drop shadows or opacity.
   - Square line caps and mitred joins, to match the square corners.
   - Give meaningful art a `<title>` or `aria-label`; mark decorative art `aria-hidden="true"`.
2. **An image generation skill or tool, if you have one**, for artwork that's too detailed to draw by hand: a rich scene, a set of themed badge icons, a detailed emblem.
   - Put the exact hex values in the prompt, and say: flat vector style, solid colour fills only, no gradients, no shadows, no glow, no outlines, no text, square composition, plain solid background in `<hex>` (or transparent).
   - Make a set in one go or with the same prompt wording, so every icon in the set has the same style, size and padding.
   - Check the result before using it: colours must match the palette, nothing glows or fades, nothing has rounded-glossy "app icon" styling. If it doesn't match, regenerate or redraw it as SVG.
   - Save as `.webp` (or `.png` if transparency is needed), cropped square, at 2× the size it's shown, in an `icons/` or `img/` folder.
3. **An icon library** (Lucide, Tabler, Phosphor and similar), only if neither of the above is available. Restyle it to match: stroke 1.8, square caps, mitred joins, `currentColor`. Don't mix two libraries on one screen.

**Never:** emoji as icons, clip art, decorative stock photos used for mood, icons from different sets side by side, a grey box or broken image where artwork should be.

### 7.2 Photos of real things

Photos are allowed when the content is something real that people need to see: products for sale, food, rooms and places, property, people (a team, an author), news events. Everything else (brand mood, "hero image of a port for a freight company", abstract concepts) stays a flat illustration (7.1).

**Where the photo comes from, in this order:**
1. Photos the user supplied.
2. An image generation skill or tool, if you have one: realistic, natural light, plain uncluttered background, and tones that sit well with the palette. Generate a set with the same prompt wording so it looks consistent.
3. If neither is available, a solid `--control` block of the right shape with a centred line icon of the subject. Never a broken image, a random stock link or a grey box with "Image" written on it.

**How photos look:**
- 0px corners, no border, no frame, no drop shadow, no rounded "polaroid" styling.
- Either full width (edge to edge) or exactly the width of their grid column.
- One aspect ratio per set (all products 1:1 or 4:5, all rooms 3:2), with `object-fit: cover`.
- One calm, consistent colour treatment across a set. Optionally make them two-colour (duotone) with the palette: a greyscale photo on a solid ink or accent block, `filter: grayscale(1); mix-blend-mode: multiply;`.
- No text over photos and no gradient scrims. If text must sit on a photo, put it on a solid ink block.
- Captions, if needed, sit under the photo in plain muted text, sentence case. No spaced capitals, no monospace coordinates.
- Product and gallery grids have no cards: photo, then name and price as plain text under it, with white space between items.
- Always set `alt` text, `width` and `height`, and `loading="lazy"` below the fold. Save as `.webp`.

---

## 8. Motion

Expressive animations and transitions are welcome. Give a screen personality with a choreographed entrance, a smooth change of view or a playful response to a tap. Keep controls responsive and content easy to follow.

Try these starting points and adjust the timing to suit the product.

- Stagger a heading and its rows with an 8px rise over 0.2s using `cubic-bezier(.22, 1, .36, 1)`.
- Slide a selection bar between tabs or transition a button's fill over 0.14s.
- Slide a collapsing list open and shut over 0.24s (section 6.9).
- Grow chart bars from the baseline or slide a bottom sheet up 28px.
- When a status changes, transition between opaque fills or briefly scale the leading dot. Keep the pill fully rounded, solid and the same size, with its dot and text visible throughout.

With `prefers-reduced-motion: reduce` or the platform equivalent, skip animations, transitions and delays. Show the final state immediately.

---

## 9. Words on screen

- Short, plain labels in Title Case. Buttons say the action: "Save Decision", "Send Invite", "Start Shift".
- Explain *why* with a heading and a sentence: "Why This Alert Fired" followed by one plain sentence.
- Use real looking sample data (`emp-0042`, `198.51.100.7`, `Route 2 (Demo)`), never "Lorem ipsum" or "John Doe".

---

## 10. Before you finish, check

- [ ] UI corners are square except for status pills and their circular dots.
- [ ] Every status has a fully rounded, opaque solid fill, a leading dot and readable text. No outlines or plain-text fallbacks. Switch between the shortest and longest states and verify that the pills stay the same size.
- [ ] No added UI shadows, glows, gradients, blur or translucent panels. Preserve effects in original logos.
- [ ] Every text button is either solid or bold-outlined with a transparent fill, never both. Close, back and info icons have no fill.
- [ ] No button text wraps or is cut off, at 375px and at 1440px.
- [ ] In each window, panel or side, buttons share one height and one gap, and every row starts and ends on the same edges with equal columns.
- [ ] Badges and stats in the same group are the same size.
- [ ] Everything that deletes or risks something is red and says what it does. Nothing else is red except errors and bad states.
- [ ] Long choices are collapsed to the chosen option, and open and close by mouse, touch and keyboard.
- [ ] Headings, buttons, tabs, labels and badges are in Title Case; only explanatory sentences are not.
- [ ] No eyebrows: nothing small, numbered, uppercase or monospace sits above a heading.
- [ ] Headings use one font, weight and style; any highlight is a marker line or a colour change on one short phrase.
- [ ] Spacing is even: same kind of gap, same size, everywhere.
- [ ] Only one accent colour, used only for actions, selection and key numbers.
- [ ] No cards or boxed panels: groups are made by space, alignment and headings, with at most one focus block on the screen.
- [ ] Space between groups is clearly bigger than space inside a group.
- [ ] Panels are easy to tell apart. Where space isn't enough, a single full-length black line (light on dark themes) separates them, and never forms a box.
- [ ] Dense screens keep extra detail behind info buttons; nothing needed for the main task is hidden.
- [ ] No scrollbar shows anywhere, including the page itself, and everything still scrolls.
- [ ] Numbers are tabular, IDs are monospace.
- [ ] Keyboard focus is visible. With reduced motion enabled, animations and transitions resolve immediately.
- [ ] Existing logos still use the original assets, proportions, colours and effects. Only newly created artwork follows the palette and SVG rules.
- [ ] Photos appear only for real things (products, food, places, people, news), with square corners, one ratio per set and no text over them.
- [ ] No emoji, no purple-on-white SaaS look.

---

## 11. Golden rules

These win over anything else in this file.

1. No fixed palette. Each product chooses its own colours within the roles in section 3.
2. The result must be clean and evenly spaced.
3. Button text never breaks onto two lines. If it would, fix the label or the layout. Buttons in the same window, panel or side share one height and one gap, their rows fill the same width, and buttons in a row are never different lengths.
4. Use solid fills throughout the UI. Keep corners sharp except on status pills and their dots. Never add UI glows.
5. Text buttons are either solid colour with no outline, or a bold outline with a transparent fill. Never an outline plus a solid colour. Close, back and info icons are plain, with no fill behind them.
6. On information dense screens, hide extra detail behind info icons that show it on hover or in a pop-up.
7. Headings, main text labels and all button text are in Title Case. Units, abbreviations and codes keep their normal form (15 min, kg, ETA), and data values keep the case they were entered in.
8. Use white space as much as possible instead of containers. Don't put content inside cards or boxes; create the distinction with space. If panels side by side are still hard to tell apart, separate them with one thin black line (light on dark themes), never a box.
9. Keep the existing logo, including any built-in glow. Never replace it with a simplified SVG to match the UI. Apply the palette and SVG rules only to new artwork. Use photos for real things people need to see.
10. No eyebrows (kickers): no small labels above headings like "02 / Pricing Plans", and no decorative uppercase text anywhere.
11. To highlight words in a heading, use a comic-style marker line under them or just change their colour. Never italics, a second font, a different weight or gradient text.
12. Hide all scrollbars, including the main page scrollbar on websites. Scrolling itself must still work.
13. Every status gets a fully rounded pill with an opaque solid fill, a leading circular dot and a visible label. Match widths and heights within a group. Never use outlines, square badges or plain text for status.
14. Expressive animations and transitions are welcome. Show the final state immediately when reduced motion is enabled.
15. Red is for errors and for actions that delete or risk something. Those are always red, and apart from bad states such as an "Off" pill, nothing else in the UI is.
16. Collapse a long choice to the chosen option and open it on click. Never collapse the main action or an error.
