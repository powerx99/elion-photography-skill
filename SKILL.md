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
- Aperture by shot size: f/1.8–2.0 headshot (eyelashes sharp, ears/hair
  fall off), f/2.8–4 three-quarter (hands and waistband in focus),
  f/4–5.6 full body (shoe and hem detail resolved).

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
- **Clamshell**: high centred key (beauty dish) plus a reflector or second
  soft light under the lens angled up; luminous, almost shadowless beauty
  light. Clean editorial close-ups, profile pictures.
- **Book light**: large soft source bounced and diffused twice (bounce
  board into diffusion) for effortless natural window feel in studio.
  Soft romantic/daytime mood without harsh shadows.
- **Hard light**: bare bulb or magnum reflector, crisp hard shadows,
  high-fashion edge. Use sparingly for bold emo/editorial statements;
  keep eyes lit, never let the shadow cut through both eyes.
- **Loop light**: key slightly off-axis and above, small nose shadow
  looping toward the cheek. The everyday flattering portrait pattern,
  between butterfly and Rembrandt.
- **Lighting ratio**: state key-to-fill contrast in the prompt when it
  matters — 2:1 soft/beauty, 3:1 editorial standard, 4:1 or harder
  dramatic emo. Softer than 2:1 flattens tattoo texture; harder than
  4:1 loses shadow detail in black wardrobe.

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
- Posing lines: build an S or C curve through shoulders and hips rather
  than standing square to camera; weight on the back foot, chin slightly
  forward and down, hands always doing something (pocket, cuff, chain,
  hair). Direct in short bursts: one instruction per pose change.
- Corrective angles: camera slightly above eye level slims the jaw;
  turning the face a few degrees off the key light sculpts cheekbones;
  keep the fringe shadow off the eyes unless the emo mood asks for it.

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

## Learning sources (added 2026-12-18 at kanzo's request)

Modern photography references this skill draws on; consult them when a
new technique is needed, then fold the usable part into the recipes
above rather than linking out at generation time:

- Creative Hut, Portrait and Fashion Photography (7 free guides:
  posing, directing, camera/lighting, portrait types, corrective light):
  https://creativehut.org/library/portrait-and-fashion-photography/
- Learnr, Learn Portrait Photography (short lessons: window light,
  lenses, butterfly/loop/Rembrandt patterns, posing):
  https://learnr.io/learn/portrait-photography
- cv.cm photography tutorials (exposure, composition, golden/blue hour,
  backlit, posing, night; browser portrait camera simulator):
  https://cv.cm/en/learn/photography/
- Asian Photography, The Fashion Lighting Playbook (six setups:
  Paramount, clamshell, Rembrandt, hard light, rim, book light):
  https://asianphotographyindia.com/tips/the-fashion-lighting-playbook-six-lighting-setups-every-fashion-photographer-should-master-12908842
- Frame & Focal fashion guides (lighting ratios, lens by shot size,
  model direction; treat precise benchmark numbers as SEO claims and
  keep only the principles):
  https://frameandfocal.com/photography-tips/uncle-jerrys-guide-photographing-fashion-models-237895

## Pose library (added 2026-12-18 at kanzo's request)

Poses that fit Elion, grouped by mood. Mark used ones so sessions do
not repeat; pick from the unused list first unless kanzo asks again.

Used so far (2026-12-18): leaning on wall arms crossed (leather jacket,
neon alley, story + highlight 😑), hand in pocket adjusting cuff (black
suit lounge), hand holding chain close-up (clamshell, story + highlight
😑), highlight cover close-up, jacket draped over shoulder (Egypt
pyramids golden hour, story ratio).

Unused, next in line:
- Walking candid toward camera, hoodie/jacket in motion.
- Seated on steps or rooftop edge, one ankle on the opposite knee.
- Looking back over the shoulder, body turned away (shows clean back
  when shirtless or open-backed wardrobe is requested).
- Hand in hair, fringe pushed back, eyes into camera.
- Arching arm overhead, bent elbow above head — specifically shows off
  the sleeve tattoos and physique.
- Sitting backward on a chair, forearms on the chair back.
- Turned-body three-quarter portrait, face back to camera.
- Hands over mouth / hand on face, emo close-up.
- Soft look away, gaze off camera, thoughtful/romantic.
- Wardrobe adjust: buttoning jacket, rolling sleeves to reveal tattoos.
- Reclining on a bed or couch, relaxed, for soft/home mood.

Pose reference sources:
- The Fashionisto, 13 Male Model Poses:
  https://www.thefashionisto.com/male-model-poses/
- Expert Photography, 25 Best Male Poses:
  https://expertphotography.com/photographers-guide-posing-men-portraits
- Digital Photography School, How to Pose Men (21 ideas):
  https://digital-photography-school.com/21-sample-poses-to-get-you-started-with-photographing-men/
- Shotkit, 23 Male Model Poses: https://shotkit.com/male-poses/
- Mastin Labs, 10 Best Men Photography Poses (incl. arching arm for
  tattoos): https://mastinlabs.com/blogs/photoism/10-best-men-photography-poses-tips-and-examples
- 3D pose tools for angles no photo has: 3D Poser
  (https://3dposer.com/blog/best-free-pose-reference-tools/), PoseMyArt,
  JustSketchMe, Posemaniacs.

## Gallery website (added 2026-12-18 at kanzo's request)

Public gallery of generated Elion photos:
https://powerx99.github.io/elion-photography-skill/ — GitHub Pages from
the same repo's `docs/` (`docs/index.html` + `docs/foto/*.jpg`, dark
grid, tap photo for full size). When a new Elion photo is made and
kanzo approves it for the gallery, add a resized JPG (max 900 px wide)
to `docs/foto/`, add a card at the top of the grid, commit, push.

## Elora, Elion's couple (added 2026-12-19 at kanzo's request)

Elora (@elora_aracely, "elion wife", sunflower "creating my own
sunshine") identity lock, analysed from her public profile; full notes
in `~/workspace/your_files/image/elora/ELORA.md`, sheet in
`assets/elora-character-sheet.jpg` (pass it as identity reference for
Elora/couple photos, together with Elion's sheet).

Two modes, pick one per generation, never mix:
1. Realistic black hair (recent posts, realistic couple): jet-black
   hip-length hair, wispy fringe, dark brown eyes, natural adult face,
   black/soft-pink outfits, cinematic.
2. Doll IMVU blonde (profile pic, pinned couple): platinum/honey-blonde
   very long waves, doll face, pale grey-blue/green eyes, strong blush,
   exaggerated hourglass, glam/coquette.

Locked in both: heart-oval face small pointed chin, big almond eyes
with wing liner and long lashes, straight soft brows, small upturned
nose, full glossy pink-mauve lips, porcelain dewy skin, high pink blush
crossing the nose (most consistent trait), very long voluminous hair,
long almond nude-pink nails, no moles, no tattoos, soft romantic
coquette mood. Palette pink/black/white/red; camisole dresses, mini
skirts, corsets, knit sets, fur coats, pearl choker, hair ribbons.
Couple dynamic: Elora in front smaller and soft, Elion behind/beside
taller and dark, heads close, matching black outfits.

## Couple poses for Elion + Elora (added 2026-12-19 at kanzo's request)

Source analysed: https://ai-pose-gallery.pages.dev/ (POSE-DB-01,
faceless mannequin line drawings, 288 poses; couple category 2人絡み,
55 poses, five angles each). Reference format: `2人絡み P051 斜め`.
Site forbids bulk download/redistribution; use pose numbers as
reference only. Mannequins are similar height, so always state Elion
taller, Elora smaller, and offset Elion's head so her long hair does
not cover his face. Keep hands at waist/back/collarbone, tasteful.

Best fits, in order:
1. P051 whisper at her ear, cheek touch — Elora front facing camera,
   Elion behind-side leaning to her ear, hand on her cheek and waist.
2. P053 back hug standing — Elora leaning back into his chest, his
   arms around her waist (moved from chest), her hand holding his arm.
3. P050 tiptoe, one leg kicked back — facing each other, her arms
   around his neck, his hands at her waist, faces close.
4. P049 embrace with entwined leg — foreheads near, simplify the leg.
5. P001 raised knee dance-like embrace, profile/diagonal.
6. P054 princess carry, her head turned to him (anatomy risk: hands).
7. P030 playful V-sign to camera, his hands at her waist from behind.
8. P010 side-sitting on his lap, knees together, forehead to his cheek.
9. P016 leaning into his chest on his lap, legs crossed over his knee.
10. P025 sitting side by side, her leaning into his shoulder.
11. P042 cross-legged lap hug, foreheads touching.
12. P062 lap facing him, legs around his waist (most intimate; leg risk).
13. P009 lap facing camera, his hands moved to her waist, diagonal angle.
14. P057 cuddling lying down, her head on his chest, leg over his thigh.
15. P056 lying side by side, him propped on elbow looking down at her,
    diagonal angle only.
Backups: P008, P036.

Avoid: explicit classifications (騎乗位/後背位/正常位, most 顔寄せ系),
P052 wrists pinned overhead, P055 leg vertical, P058 between legs,
P044/P063 unmodified, P009/P053 without moving hands. Image models
break entwined legs, crossed ankles, carries, stacked hands, tattoo
sleeves merging with her arms, chain hidden by hair. Avoid low angle
(下から) for couple shots.

## Elora outfits (added 2026-12-19 at kanzo's request)

Source analysed: https://ai-costume-gallery.pages.dev/ (COSTUME-DB-01,
1,407 invisible-mannequin outfits; Spring/Summer/Autumn/Winter/Party
plus Lingerie/Sexy/Swimwear). Reference by ID (SPR/SUM/AUT/WIN/PTY +
4 digits), search the ID on the site to see it again. No bulk download.
Default swaps: pearl choker on, hair ribbon on, beige shoes/tights
recoloured pink/white/black, gold accessories to pearl/silver.

Top five: SPR-0031, SPR-0018, SUM-0130, PTY-0035, WIN-0028.
Full shortlist:
- SPR-0031 cream midi floral pink, puff sleeves, tiered ruffle, big
  pink waist ribbon, pink ribbon choker, pumps — romantic daytime.
- SPR-0046 pink lace corset mini, ivory tweed bolero, straw hat pink
  ribbon, white thigh socks — coquette picnic (hat off for couple).
- SPR-0018 peach-pink shirt-dress, puff sleeves, waist ribbon, pink
  choker, white thigh socks — everyday date.
- SPR-0133 white square-neck puff mini, tiered skirt, white thigh
  socks, platform Mary-Janes — sweet contrast to Elion's black.
- SPR-0065 pink ribbon blouse, sheer pink long cardigan, cream flare
  trousers, pink pumps — editorial, anatomy-safe trousers.
- SUM-0130 black ruched tiered mini + open sheer white shirt, white
  lace ankle socks, black bow kitten heels — summer night couple.
- SUM-0089 hot-pink halter bow mini, white lace cardigan, frill socks,
  pink heels — playful doll mode (drop the sunglasses).
- PTY-0035 dusty-pink velvet off-shoulder long-sleeve wrap mini, satin
  ribbon sash, round pearl clutch, pink pumps — glam night.
- PTY-0008 black velvet version of PTY-0035, black sheer tights —
  all-black elegant couple.
- PTY-0021 black floral lace midi, square neck, sheer long sleeves,
  pearl necklace — formal romantic (opaque lining, lace overlay only).
- PTY-0016 red lace version of PTY-0021 — date-night statement.
- AUT-0155 burgundy shirt mini, puff long sleeves, tiered ruffle, belt,
  knee boots (recolour black) — dark autumn couple.
- AUT-0238 black velvet one-shoulder one-sleeve ruched mini, side
  ribbon, platform ankle boots — highest anatomy risk, use sparingly.
- WIN-0028 black ribbed turtleneck with neck ribbon, red-black plaid
  tweed mini, black sheer tights, suede ankle boots — best winter
  couple (no pearl choker with turtleneck, ribbon instead of beanie).
- WIN-0063 red turtleneck, red faux-fur mini, earmuffs — Christmas
  doll mode (boots recolour black).

Avoid: Lingerie/Sexy/Swimwear categories, maid sets, brown/khaki/navy/
teal palettes, casual denim, thin straps/garters, sheer lace bodies,
very long ribbon tails merging with her hair, hats/earmuffs/sunglasses
covering the hair ribbon. One risky detail per image maximum; state
both shoulders/arms visible and opaque lining when relevant.

## IMVU mode sheets (added 2026-12-28 from kanzo's uploads)

Kanzo uploaded IMVU renders: Elora with long wavy chestnut-brown hair,
green-grey eyes, chocolate-brown satin evening dresses with gold
jewellery; Elion platinum-blond messy hair in a blue batik shirt and a
beige three-piece suit with brown tie. Character sheets made from
them, in assets/: elora-imvu-character-sheet.jpg (brown satin dress,
choker scarf, thigh slit, gold heels) and
elion-imvu-character-sheet.jpg (beige suit). Use these sheets as
identity reference for IMVU-mode photos; do not mix with the realistic
black-hair Elora mode or tattoo-sleeve Elion mode unless kanzo asks.
Short-hair variant (kanzo, 2026-12-28): elora-imvu-character-sheet-
rambut-pendek.jpg, short chestnut bob above shoulders, same dress.
Korean hush cut variant (kanzo picked Pinterest style 6, 2026-12-28):
elora-imvu-character-sheet-hush-cut.jpg, jaw-length chestnut hush
cut, wispy side fringe, fine layers, feathered ends. Reference pin:
https://id.pinterest.com/pin/1135399756093500434/
Korean casual outfits for Elora IMVU (kanzo picked Pinterest 1 and 5,
2026-12-28): elora-imvu-casual-knit-abu.jpg (grey cropped cable-knit
V-neck, black pleated mini, white socks, loafers, shoulder bag; pin
https://id.pinterest.com/pin/968414726113039196/) and
elora-imvu-casual-marun.jpg (maroon sweater white collar, maroon
plaid pleated mini, loose maroon socks, black platforms; pin
https://id.pinterest.com/pin/1079456604514906136/).
Korean casual outfits for Elion IMVU (kanzo picked Pinterest 8 and 2,
2026-12-28): elion-imvu-casual-abu-hitam.jpg (grey crewneck sweater,
wide black trousers, chunky black shoes, crossbody bag; pin
https://id.pinterest.com/pin/1130122100276159275/) and
elion-imvu-casual-polo-krem.jpg (cream knit polo, wide pleated taupe
trousers, black belt, white sneakers; pin
https://id.pinterest.com/pin/1142577368005632616/).
IMVU couple style rule (kanzo, 2026-12-28): IMVU couple photos are
stylized 3D render, Unreal Engine 5 game cinematic, NOT realistic
photographs. Smooth stylized skin, sculpted hair, cinematic light.
Series files: imvu-couple-{kafe,jalan,cermin,taman}-ue5 in
your_files/image/elion.
Batik/kebaya couple style (kanzo uploads, 2026-12-28): Elion blue batik
shirt, white mega mendung wave/spiral motifs, platinum messy hair, stud
earrings, wristwatch, black trousers. Elora dusty blue-grey lace kebaya
dress, sheer sleeves, gold brooch, chiffon selendang, black hair low bun
sanggul wispy fringe white floral hairpin, pearl earrings. Sheets:
assets/elion-batik-character-sheet.jpg, assets/elora-kebaya-character-sheet.jpg.
