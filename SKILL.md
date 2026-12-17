---
name: figma-technical-patterns
description: Working Figma Plugin API patterns for building token-driven design systems through code or an AI agent. Use when binding variables to fills, spacing, radius, text styles or effects, building component variant sets, importing icons, or validating that a file is really wired to its tokens.
---

# Figma technical patterns

Working code for the Figma Plugin API (for example through the Figma MCP `use_figma` tool). It covers the design-system mistakes that look fine on screen and cost rework later.

Load this alongside the `figma-use` and `figma-generate-library` skills. Those explain how to call the tools (page switching, font loading, return values). This file explains what a design system needs once tokens are involved.

Status: the two items marked "retested" were checked again in December 2026. The rest come from real builds and have not been re-tested since. Figma changes, so verify before relying on any of it.

## 1. Bind every color at creation time, never after

```javascript
const paint = figma.variables.setBoundVariableForPaint(
  { type: 'SOLID', color: { r: 0.5, g: 0.5, b: 0.5 } }, // fallback only
  'color',
  targetVariable
);
node.fills = [paint];
```

The literal color is a required fallback. Once the variable is bound, Figma renders whatever the variable resolves to.

Never set `node.fills = [{ type: 'SOLID', color: {...} }]` for something that should be a token. It renders identically but has no token connection. You only find out when you change the token and nothing updates.

Do not set raw numbers "to bind later". Retrofitting bindings usually means rebuilding the section.

## 2. Binding non-color properties (spacing, radius, stroke)

```javascript
frame.setBoundVariable('itemSpacing', spacingVar);
frame.setBoundVariable('paddingTop', spacingVar);
rect.setBoundVariable('topLeftRadius', radiusVar); // each of the 4 corners needs its own call
rect.setBoundVariable('strokeWeight', widthVar);
```

## 3. Text: bind through a Text Style

Retested (December 2026): `setBoundVariable` accepts `fontSize`, `lineHeight`, `fontFamily` and `fontStyle` on a plain text node and on a Text Style. Earlier versions of this file claimed only Text Styles could hold the binding. That was wrong.

Text Styles are still the better route, as a design choice: one style carries the tokens, and every node using it stays in sync.

```javascript
const style = figma.createTextStyle();
style.name = 'Heading/H2';
style.fontName = { family: 'Inter', style: 'Bold' }; // literal fallback, set first
style.fontSize = 32;
style.lineHeight = { value: 40, unit: 'PIXELS' };
style.setBoundVariable('fontFamily', familyVar);
style.setBoundVariable('fontStyle', weightVar);
style.setBoundVariable('fontSize', scaleVar);
style.setBoundVariable('lineHeight', lineHeightVar);

await textNode.setTextStyleIdAsync(style.id);
textNode.characters = 'Some text';
```

If line height is token-driven, create dedicated `line-height/*` primitives next to the font-size scale. They are easy to forget.

## 4. Showing Light and Dark side by side

A node resolves variables using the mode active for its collection. To show both modes in one document, force the mode on a wrapping frame. `explicitVariableModes` is read-only on shapes like rectangles.

```javascript
const modeWrap = figma.createFrame();
modeWrap.setExplicitVariableModeForCollection(colorCollection, modeId);
const swatch = figma.createRectangle();
swatch.fills = [figma.variables.setBoundVariableForPaint({ type: 'SOLID', color: { r: 0, g: 0, b: 0 } }, 'color', someVar)];
modeWrap.appendChild(swatch);
```

## 5. Effects: color binds, alpha does not

```javascript
let effect = {
  type: 'DROP_SHADOW',
  color: { r: 0, g: 0, b: 0, a: 1 }, // fallback; alpha is ignored once color is bound
  offset: { x: 0, y: 4 },
  radius: 8,
  spread: -2,
  visible: true,
  blendMode: 'NORMAL'
};
effect = figma.variables.setBoundVariableForEffect(effect, 'color', shadowColorVar);
effectStyle.effects = [effect];
```

Figma cannot bind alpha separately from color on an effect. If a shadow step needs a specific opacity, bake it into the token's own RGBA value. That token is then a literal composed value, not a pure alias of a primitive. It is a deliberate exception to "always alias a primitive".

```javascript
shadowToken.setValueForMode(lightModeId, { r: 0.05, g: 0.04, b: 0.04, a: 0.10 });
shadowToken.setValueForMode(darkModeId, { r: 1, g: 1, b: 1, a: 0.10 });
```

If several steps of a scale need different opacities, create one token per step. A single token carries only one baked-in alpha.

Apply an existing Effect Style instead of rebuilding the effect by hand:

```javascript
await node.setEffectStyleIdAsync(effectStyle.id);
```

This keeps demonstrations matching the real style after it is edited.

## 6. Validate: scan for "unbound" and "bound to the wrong tier"

These are two different bugs and need two checks.

```javascript
// Unbound: the color has no variable at all
function isUnbound(paint) {
  return paint.type === 'SOLID' && !paint.boundVariables;
}

// Wrong tier: bound to a raw palette color instead of a semantic token.
// It renders correctly today but breaks "swap the primitive, everything updates".
const primitiveVarIds = new Set(/* IDs of every variable in your Primitives collection */);
function isBoundToWrongTier(paint) {
  const id = paint?.boundVariables?.color?.id;
  return id && primitiveVarIds.has(id);
}
```

Run both scans on every page after any batch of token or style work, not only the page you edited. A rebind can affect shared styles used elsewhere.

Exclude sections whose purpose is to show primitives directly, such as a palette reference grid. Find them by walking up the parent chain to a known container, not by layer name. Default names like "Rectangle" tell you nothing.

## 7. Documentation text that mirrors token data must be generated

If a table shows a token's resolved value (shadow offsets and opacity, a hex code, a computed line height), generate the text from the live object when you build the table:

```javascript
function shadowSpec(effects) {
  return effects.map(e =>
    `${e.offset.x} ${e.offset.y} ${e.radius}${e.spread ? ' ' + e.spread : ''} /${Math.round(e.color.a * 100)}%`
  ).join(', ');
}
```

A hand-typed string goes stale the first time the token is tuned, and tokens get tuned a lot. After just two token fixes, most value cells in one hand-typed table were wrong. Never type a value twice.

## 8. Variant sets and size

Multiplying variant axes (Size × Style × State) grows fast. A common rule of thumb is to keep one `ComponentSet` under about 30 variants. If you exceed that, split along the axis with the least shared behavior, usually Style, and build each as its own `ComponentSet`.

## 9. Icons placed inside component variants

Retested (December 2026): creating an icon instance with `createInstance()` inside a component set variant worked in every setup tried (single components, one- and two-variant sets, sets with an `INSTANCE_SWAP` property). An earlier build had instances come out empty (`mainComponent` correct, `.children` empty). It no longer reproduces, so Figma likely fixed it.

The pattern below stays as a safe default. Build one reference component by hand, then clone it for each variant. Cloning duplicates a finished node and keeps real instances.

```javascript
const original = await figma.getNodeByIdAsync(handBuiltComponentId);
for (const variant of allVariantSpecs) {
  const clone = original.clone();
  clone.name = variant.name;
  // apply padding, color and state differences per variant
}
```

If you hit an empty instance on an older file or runtime, use detach-and-move as a fallback:

```javascript
const scratch = figma.createFrame();
page.appendChild(scratch);
const inst = iconComponent.createInstance();
scratch.appendChild(inst);
const detached = inst.detachInstance(); // static geometry, no longer an instance
targetSlotInsideVariant.appendChild(detached);
scratch.remove();
```

The cost: the result is static geometry. You lose instance swap, and a later change to the source icon means redoing every copy.

## 10. Importing real icon vectors: SVG relative commands

`vector.vectorPaths` only accepts absolute path commands (`M`, `L`, `H`, `V`, `C`, `Q`, `A`, `Z`). Icon SVGs often use lowercase relative commands (`m`, `l`, `h`, `v`). Convert the coordinates, not just the spacing:

```javascript
// SVG source: "m6 9 6 6 6-6"  ->  Figma needs: "M6 9 L12 15 L18 9"
vector.vectorPaths = [{ windingRule: 'NONE', data: 'M6 9 L12 15 L18 9' }];
vector.strokeCap = 'ROUND';
vector.strokeJoin = 'ROUND';
```

A `<circle>` maps cleanly to `figma.createEllipse()` with strokes. Import only the icons you need, not a whole library up front.

## 11. Icon shapes need SCALE constraints

New shapes default to `MIN/MIN` constraints. When you resize a component that contains one, such as shrinking a 24px icon to 12px, the frame resizes but the artwork stays at its original size and clips.

```javascript
vector.constraints = { horizontal: 'SCALE', vertical: 'SCALE' };
```

Set this when you create any shape meant to be resized through its parent.
