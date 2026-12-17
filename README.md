# Figma technical patterns

Working Figma Plugin API patterns for building token-driven design systems through code or an AI agent.

These are mistakes that look fine on screen. A color can look bound to a token and not be bound at all. A documentation table can look right and be out of date. None of it shows until you change a token and something fails to follow.

## What is in it

`SKILL.md` holds eleven patterns, each with working code:

1. Bind colors when you create them, not after
2. Bind spacing, radius and stroke
3. Bind text through Text Styles
4. Show Light and Dark side by side
5. Effects: color binds, alpha does not
6. Two scans: unbound fills and fills bound to the wrong tier
7. Generate documentation text from live tokens
8. Keep variant sets a manageable size
9. Icons inside component variants
10. Importing icon vectors (relative SVG commands)
11. Constraints so icons scale

## How to use it

As a Claude skill: copy `SKILL.md` into a skill folder (for example `figma-technical-patterns/SKILL.md`) and add it where your setup loads skills. Use it together with the `figma-use` and `figma-generate-library` skills, which explain how to call the Figma tools.

As a plain reference: read `SKILL.md` directly. It is ordinary Markdown.

## Status

Two items were re-tested in December 2026:

- Text size, line height, font family and font style can be bound on a plain text node as well as on a Text Style.
- Creating an icon instance inside a component set variant worked in every setup tried. An earlier build had these come out empty, so Figma probably fixed it. The clone-from-a-hand-built-component pattern is kept as a safe default.

The other patterns come from real builds and have not been re-tested since. Figma changes, so check before relying on any of them.

## Contributing

Corrections and new patterns are welcome. If you find that a pattern no longer holds, say what you tested and which Figma version or runtime you used.

## License

MIT. See `LICENSE`.
