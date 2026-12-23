---
name: social-media-image
description: Transform a user-provided portrait or selfie into a clean, professional social media profile image while preserving the subject's identity and natural head proportions. Use when the user asks to use the "social-media-image" skill, create a social media profile picture, convert a casual photo into a professional headshot, or apply their profile portrait style.
---

# social-media-image

Turn a casual selfie or photo into a polished, studio-grade social media profile image while keeping the subject's recognizable face and natural proportions.

## When to Use

- The user explicitly asks for the `social-media-image` skill or mentions "social-media-image".
- The user wants a social media avatar or profile portrait generated from an attached image.
- The user asks to make a casual photo look professional with identity preservation.

## Steps

1. **Require a source image**: Use the image the user attaches in the turn as the identity reference. If no image is attached, ask for one before generating.
2. **Preserve facial identity**: Keep the person's facial features, expression, skin tone, and hair texture consistent with the source photo. Do not swap in a different person's face.
3. **Apply the professional portrait look**:
   - Frame as a centered head-and-shoulders studio portrait.
   - Use a clean, neutral studio backdrop (soft light gray or subtle gradient) with balanced soft lighting.
   - Upgrade attire to smart-casual or business-casual (for example, a tailored dark blazer over a crisp white crew-neck t-shirt).
4. **Maintain natural proportions**: Keep head size balanced relative to the shoulders and frame. Avoid exaggerating or shrinking the head unnaturally unless the user explicitly asks for a specific percentage adjustment.
5. **Handle follow-up refinements**: Apply targeted edits (lighting, background, framing, or subtle scale adjustments) while keeping identity intact.

## Gotchas

- Do not copy clothing, pose, or face details from unrelated style-inspiration galleries unless the user explicitly asks to adopt them.
- Avoid heavy retouching or plastic skin smoothing that erases natural texture.
- Confirm the output still reads as the same person at small avatar sizes.
