---
name: image-reactions-generator
description: Generate a consistent set of professional studio reaction portraits from a single user-provided photo and package them into a ZIP archive. Use when the user asks to use the "image-reactions-generator" skill, create reaction images from a photo, or zip a set of reaction portraits.
---

# image-reactions-generator

Create a cohesive set of professional studio reaction portraits from one source photo and bundle the results into a ZIP file.

## When to Use

- The user explicitly asks for the `image-reactions-generator` skill or mentions "image-reactions-generator".
- The user wants multiple reaction expressions generated from a single attached portrait and delivered as a ZIP archive.

## Steps

1. **Require a source photo**: Use the image attached in the current turn as the identity reference. If no image is attached, ask for one before generating.
2. **Preserve identity and styling**: Keep the person's facial features, hair, skin tone, and natural proportions consistent across every reaction. Use a clean, neutral gray studio backdrop with soft lighting and smart-casual attire (such as a dark blazer over a white crew-neck t-shirt).
3. **Generate the reaction set**: Produce a set of distinct, zoomed-in head-and-shoulders reactions matching the conversation's style:
   - Surprised / open-mouth reaction with raised hand
   - Shocked / hands on cheeks
   - Excited / pointing forward
   - Mind-blown / hands on head
   - Thinking / hand on chin
   - Approving / thumbs up
   - Idea / pointing upward
4. **Package into a ZIP**: Export the generated images into a single `.zip` archive when a file-generation or packaging tool is available. If direct ZIP creation is unavailable in the active runtime, generate the reaction images in chat and explain that the archive could not be built automatically.

## Gotchas

- Avoid heavy skin smoothing or drifting facial identity between reactions.
- Check hand anatomy and finger counts on expressive poses before finalizing.
- Keep framing consistent so the set works cleanly for thumbnails and social posts.