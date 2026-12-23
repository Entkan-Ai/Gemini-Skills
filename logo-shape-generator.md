---
name: logo-shape-generator
description: Generate a minimalist, flat black-only logo mark or shape from a brand or company name (Latin or Arabic). Use when the user asks to create a logo shape, emblem, icon, or mark from a name, especially in pure black minimalist vector style without gradients, 3D effects, or AI slop.
---

# logo-shape-generator

## Summary

Turn a given brand or company name into a clean, minimalist, flat black-only geometric logo mark or shape.

## When to Use

- The user gives a brand, startup, or company name and asks for a logo shape, mark, emblem, or icon.
- The user wants a black-only, minimalist, flat vector identity without gradients, glows, or busy AI-generated clutter.
- The user wants bilingual or script-inspired minimalist marks (for example, Latin and Arabic names).

## Steps

1. Extract the core meaning, phonetics, and script cues from the provided name (supporting Latin, Arabic, or bilingual names).
2. Design a single, high-craft geometric mark or emblem that balances simplicity, negative space, and distinct silhouette.
3. Keep the mark strictly black-only (`#000000` or deep ink black) on a transparent or clean flat background.
4. Generate the image with `image_generation_tool:generate_image` using `aspect_ratio: "1:1"` and flat, front-facing vector framing.
5. Include only the requested name text when a wordmark is requested; if the user asks only for the shape or mark, omit text completely.
6. Return the generated image using `<Image src="..." alt="..." />` without repeating raw `SKILL.md` contents.

## Gotchas

- Avoid neural-network webs, glowing lines, 3D bevels, drop shadows, mockups, or gradients.
- Do not make the icon oversized relative to the wordmark when pairing a shape with text; keep proportions balanced and compact.
- Ensure no extra words, slogans, or placeholder text appear in the generated image.