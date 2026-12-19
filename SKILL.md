# Elion Photography

Professional photography direction for kanzo's character **Elion**
(Instagram @elion_9999999; couple Elora, @elora_aracely). Created at
kanzo's request 2026-12-18 ("Buatkan skill fotografi untuk foto karakter
Elion"). Use whenever kanzo asks for an Elion photo, portrait, selfie,
photoshoot concept, or an image prompt for Elion. The goal: every result
looks like a professional photograph of the same person, not AI art.

Mirrored to the public GitHub repo
https://github.com/powerx99/elion-photography-skill (kanzo's choice,
2026-12-18, "biar bisa dikembangkan"); local clone
`~/workspace/github/elion-photography-skill/`. When this skill changes,
update both copies and push the repo.

## Identity lock (never change without kanzo)

Reference files in `assets/` beside this skill — always pass the character
sheet as the identity reference when generating/editing an image, plus the
selfie or emo shot when the pose is close to one of them:

- `assets/elion-character-sheet.jpg` — front / 3/4 / back / side + face
  close-up. The master reference.
- `assets/elion-selfie.webp` — POV selfie looking at camera.
- `assets/elion-emo.webp` — casual outfit, emo expression, head down.

Locked traits from those references (kanzo's character, 2026-12-18):

- Young man, platinum-blond messy hair, fringe falling over the forehead.
- Silver chain necklace, small earring.
- Full-sleeve tattoos on both arms, chest tattoo on the right side,
  script tattoo on the left abdomen, clean back with no tattoo.
- Signature wardrobe: open black hoodie, black cargo trousers / black
  shorts. Wardrobe changes only when kanzo asks; identity traits stay.
- Mood range: soft/romantic ("her sunshine, her home" — his bio line for
  Elora) through emo/melancholic. He is Elora's husband in their story;
  couple photos only when kanzo asks.

## Photography direction

Pick one recipe per shot and state it; do not mix everything at once.

### Lens and framing

- Portrait close-up: 85 mm, f/1.8, shallow depth of field, eyes tack sharp.
- Half body: 50 mm, f/2.8. Full body / fashion: 35 mm, f/4.
- Selfie POV: 24 mm wide, arm's-length, slight high angle (his existing
  selfie look).
- Instagram formats: 4:5 portrait for feed, 1:1 for profile, 9:16 story.

### Lighting recipes

- **Golden hour**: warm backlight, sun flare at frame edge, soft fill on
  face, warm skin tones. Romantic/sunshine mood.
- **Rembrandt**: one key light 45° side and above, triangle of light on
  the shadow cheek, dark background. Moody/emo portrait.
- **Butterfly**: light centred above camera, soft shadow under nose.
  Clean beauty/editorial look.
- **Window light**: large soft source from one side, gentle falloff,
  indoor candid feel.
- **Neon night**: teal/magenta practicals, rim light on blond hair,
  wet-street reflections. Night city mood.
- **Overcast soft**: diffused daylight, low contrast, muted colours.

### Composition and posing

- Rule of thirds, headroom small, eyes on the upper third line.
- Poses that fit Elion: looking into camera (soft or intense), head
  bowed emo, hand in hair, hood up/down, chain held or visible, arms
  crossed showing sleeves, sitting on steps/rooftop edge, walking shot
  with motion in the hoodie.
- Expression direction is explicit: soft smile, neutral intense, sad
  downcast, laughing candid. Never default to a blank stare.
- Backgrounds: plain studio backdrop, city rooftop at dusk, rain window,
  sunflower field (ties to Elora's sunshine theme), bedroom mirror,
  street neon. Background stays secondary: blur it (bokeh) unless the
  scene is the point.

### Colour grade

- Warm romantic: lifted shadows, warm highlights, soft contrast.
- Emo: desaturated, cool shadows, deeper blacks, slight grain.
- Editorial: clean neutral, true skin tone, crisp contrast.
- Always: realistic skin texture with pores, catchlights in eyes,
  individual hair strands, tattoo lines sharp and consistent.

## Prompt template (image generation)

Write prompts in English for the image model; talk to kanzo in Indonesian.

```
Professional photograph of the same young man from the reference image,
platinum-blond messy hair, silver chain necklace, small earring,
full-sleeve tattoos on both arms, right chest tattoo, [wardrobe],
[pose and expression], [location/background], shot on 85mm lens at f/1.8,
[lighting recipe], shallow depth of field, realistic skin texture,
catchlights in eyes, sharp focus on eyes, [colour grade],
editorial photography, 4:5 portrait
```

Negative / avoid: different person, changed face, changed hair colour,
missing or extra tattoos, clean arms, cartoon, illustration, CGI render,
plastic skin, deformed hands, extra fingers, blurry eyes, watermark, text.

## QA before sending

Check the result against the character sheet: same face, platinum hair,
chain + earring present, both sleeve tattoos present and plausible,
chest/abdomen tattoos when visible, hands/fingers correct, eyes sharp,
lighting matches the chosen recipe. If identity drifted, regenerate with
the sheet reference rather than sending a different-looking Elion.
Name choices made for kanzo (pose, location, grade) when he did not
specify them; keep earlier versions when iterating.
