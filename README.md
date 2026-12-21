<p align="center">
  <img src="assets/stoa-banner.svg" alt="Stoa: a cluttered website snaps into a clean layout built on white space" width="100%">
</p>

# Stoa

Stoa is a design guide written for AI agents. Hand it to any coding or design agent and the screens it builds come out flat, bold and sharp, with white space doing the work that cards and shadows usually do.

It's named after the stoa, the plain colonnade where the Stoics taught: square pillars, open space between them, nothing added for show.

## What It Asks For

- Sharp 0px corners and solid colours across the UI, with fully rounded pills for status labels.
- Equal-sized status pills with an opaque solid fill, a leading dot and readable text. No outlines or plain-text statuses.
- Original logos stay intact, including any built-in glow. Keep added shadows, glows and gradients off the UI.
- White space instead of containers. Content sits on the page, grouped by space, alignment and bold headings. A thin black line separates panels only when space isn't enough.
- One accent colour, chosen for the product. There is no fixed palette.
- Bold, tightly tracked headings and Title Case labels and buttons.
- Buttons that are either solid or bold-outlined and never wrap onto two lines. In one window or side they share the same height, the same gap and the same full width.
- Red for errors and for actions that delete or risk something, and nothing else.
- Long choices collapsed to the chosen option, opened with a click.
- Extra detail tucked behind info buttons on busy screens.
- New icons and artwork made in the product's own colours, as SVG or with image generation.
- Expressive animations and transitions that respect reduced motion preferences.

The full rules, layouts for phone, desktop and web, components and a final checklist are in [DESIGN.md](DESIGN.md).

## Before And After

The same prompt, given to an AI agent twice in fresh sessions: once on its own, and once with "Read DESIGN.md first and follow it." added. The divider sweeps across to show the difference.

### A Marketing Site

Both versions built by **Gemini 4 Neon** (Extra High) in Antigravity.

<p align="center">
  <img src="assets/stoa-before-after.gif" alt="A freight company website built from a plain prompt, compared section by section with the same site built following Stoa" width="100%">
</p>

<details>
<summary>The prompt used</summary>

```
Build a single-file HTML desktop website for Tidewell, a small freight shipping company. Include a top navigation bar, a hero section with a headline and call-to-action buttons, a shipment tracking section with a table of 8 active shipments (ID, origin, destination, status, ETA, weight, carrier), three pricing plans with a button each, a "How It Works" section with 4 steps, and a footer with contact details and links. Use realistic sample data. Design it for a 1440px wide screen.
```

</details>

### A Busy Dashboard

Both versions built by **GPT 6.3 Astra** (High effort) in Codex.

<p align="center">
  <img src="assets/stoa-before-after-dashboard.gif" alt="A hospital emergency department dashboard built from a plain prompt, compared with the same dashboard built following Stoa" width="100%">
</p>

<details>
<summary>The prompt used</summary>

```
Build a single-file HTML desktop dashboard for the emergency department of a 300-bed hospital. Include a header with the hospital name and current time, a summary of key numbers (patients waiting, average wait time, beds free, ambulances arriving), a live patient queue table with 12 patients (ID, age, complaint, triage level 1 to 5, wait time, assigned doctor, status), a bed map showing 24 beds and whether each is free, occupied, being cleaned or reserved, an alerts list, a filter and search bar for the queue, and a detail panel for the selected patient with their vitals and action buttons. Use realistic sample data. Design it for a 1440px wide screen.
```

</details>

## How To Use It

Copy [DESIGN.md](DESIGN.md) into your project, then tell your agent to follow it. For example, add this line to your `CLAUDE.md`, `AGENTS.md` or other agent instructions:

```
Read DESIGN.md before building or restyling any screen, and follow it.
```

Or put it straight into a prompt:

```
Build a sign-in page for a staff portal. Follow the design guide in DESIGN.md.
```

The guide works for web, mobile web, desktop and native apps, in light or dark themes.

## Banner

The banner is available as an animated [SVG](assets/stoa-banner.svg) and a [GIF](assets/stoa-banner.gif).

## License

Stoa is released under the [MIT License](LICENSE). Use it, change it and share it freely.
