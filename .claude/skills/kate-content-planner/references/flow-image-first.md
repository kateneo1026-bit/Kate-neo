# Flow method v4: image first, short prompts (from 4 Dec 2026)

**Why:** the 300-word text-to-video prompts (standard v3 written in full) produced clips with many mistakes on the **free Veo 3.1 Lite** model. Long prompts with many objects, two subjects that touch (a hand stroking a cat), text on objects and several instructions per clip are too much for a small, fast model: it drops or mixes details.

**The fix: two steps, and much shorter prompts.**

## Step 1 · Make the perfect still image (Flow image generation)
- Prompt: **40–70 words**. One subject, 1–3 objects, one place, one light source, lens/shot, style.
- Generate 2–4 versions, **pick the best**, and fix it with a small edit prompt if needed ("make the window dark", "remove the second ring").
- Check it like a photo: hands, paws, text, rain inside, etc. Mistakes are cheap to fix here.

**Image prompt template:**
`[shot + lens], [main subject + its look], [1–3 objects], [place + time of day], [one light source + direction], photorealistic photograph, natural textures, warm brown and cream tones, shallow depth of field, vertical 9:16, no text, no logos`

## Step 2 · Animate it (Flow "Frames to Video", the image as the first frame)
- Prompt: **15–35 words**, about **movement only** (the image already holds the look).
- **One** subject movement + **one** environment movement + **one** camera move.

**Motion prompt template:**
`[subject does one small, slow thing]. [one ambient movement: steam / rain / flame / dust]. Camera [one slow move]. Realistic, natural motion, no morphing, no new objects.`

## Rules that cut mistakes
1. **One subject per clip.** Hand OR cat OR object. Never a hand touching a cat, never two people.
2. **Small, slow movements:** a blink, breathing, steam, rain, a flame, a page lifting, a slow push-in. No walking hands, no pouring + lifting, no picking up and putting down.
3. **No text-heavy objects close up** (books open at the camera, signs, tablets, maps). Keep them closed, side-on or far and blurred.
4. **Fewer objects:** max 3 in the image.
5. **Same image style for every clip of a reel** (same light, same palette): consistency comes from the images.
6. The Cinematic Generation Standard still applies, **compressed**: lens + light source + textures + palette in a few words, not full sentences.
7. **Credits:** an image is cheap compared with a failed 10-credit clip. Only animate an image you'd already post as a photo.
8. If a key clip fails twice on Lite, try **Veo 3.1 Fast** once (≈20 credits), only for the hook clip.
