<p align="center">
  <img src="assets/stoa-banner.svg" alt="Stoa: a design guide for flat, bold, sharp interfaces built on white space" width="100%">
</p>

# Stoa

Stoa is a design guide written for AI agents. Hand it to any coding or design agent and the screens it builds come out flat, bold and sharp, with white space doing the work that cards and shadows usually do.

It's named after the stoa, the plain colonnade where the Stoics taught: square pillars, open space between them, nothing added for show.

## What It Asks For

- Sharp 0px corners and solid colours. No shadows, glows or gradients.
- White space instead of containers. Content sits on the page, grouped by space, alignment and bold headings.
- One accent colour, chosen for the product. There is no fixed palette.
- Bold, tightly tracked headings and Title Case labels and buttons.
- Buttons that are either solid or bold-outlined, never wrap onto two lines, and match in size within a group.
- Extra detail tucked behind info buttons on busy screens.
- Icons and artwork made in the product's own colours, as SVG or with image generation.

The full rules, layouts for phone, desktop and web, components and a final checklist are in [DESIGN.md](DESIGN.md).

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
