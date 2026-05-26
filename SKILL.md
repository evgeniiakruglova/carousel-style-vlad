---
name: carousel-style-vlad
description: >
  Vlad Yasko's carousel style key, the visual standard for all Instagram carousels.
  Use when the user asks to make a carousel, write a prompt for a carousel, create slide visuals,
  or asks "what style should the carousel be in". Automatically append this style key
  to any prompt for generating carousel visuals (Nano Banana Pro, Midjourney, DALL-E, etc).
  Do NOT use for stories, reels, or posts without slides.
---

# Vlad Yasko's Carousel Style Key

## Concept

Minimalism plus contrast. The black background is not emptiness, it is an accent.
Every slide breathes. On text slides, the text is the only visual element.
The cover stops the scroll through a strong photograph with a dark overlay.

Reference style: Angela's carousels (Vlad's friend), a proven working formula.

---

## VISUAL STANDARD

### Technical parameters
- **Format:** 9:16 vertical, 1080x1920px
- **Instagram aspect ratio:** 4:5 (feed crop 1080x1350px)

### Color palette
```
Slide background:    #000000  (pure black)
Primary text:        #FFFFFF  (white)
Accent color:        #F5C518  (warm yellow / gold)
Photo overlay:       rgba(0,0,0,0.60)  (60% darkening)
```

### Typography
```
Cover headline:      Inter ExtraBold / Neue Haas Grotesk Bold
                     UPPERCASE, white, large (about 72 to 90pt)
                     Maximum 3 lines

Accent (yellow):     Inter SemiBold, sentence case
                     Used for 1 to 2 key phrases per slide

Body text:           Inter Regular, white, sentence case
                     18 to 22pt, line height 1.5
```

### Cover (Slide 0)
- Full-bleed photo of a person, confident pose, readable face
- Dark overlay 55 to 65% over the photo
- Text positioned in the lower 35 to 40% of the slide
- Cover text structure:
  ```
  [MAIN HEADLINE UPPERCASE]              white, ExtraBold
  [YELLOW ACCENT, short phrase]          yellow #F5C518
  [Subtext in regular font]              white, Regular
  ```

### Text slides
- Background: pure black #000000
- Text: white, regular weight
- 1 slide equals 1 thought
- Maximum 4 to 5 lines of text
- Key words or phrases in yellow #F5C518
- Large top and bottom padding (white space is the design)
- No icons, frames, or decorative elements

---

## PROMPT TEMPLATE FOR NANO BANANA PRO

When generating any visual for Vlad's carousels, append this block to the end of the prompt:

```
STYLE REQUIREMENTS:
Format: vertical 9:16, 1080x1920px
Color grade: deep rich blacks, warm amber highlights,
             cool blue undertones in shadows
Photorealistic, editorial quality, slight film grain
Cinematic depth of field
Mood: [defined by the slide topic]
NO text overlays, NO watermarks
```

---

## APPLICATION SCENARIOS

### When you need a cover visual
Use a real photo of Vlad or a person from the carousel topic.
Add a dark overlay in the editor (Canva, Figma, Unfold).
If there is no photo, generate one through Nano Banana Pro with this prompt:

```
[Description of the person or scene].
Cinematic portrait/scene, vertical 9:16 format.
Dark moody atmosphere, deep shadows.
Color grade: warm amber highlights, cool blue shadows.
Photorealistic, editorial photography style,
35mm film grain, shallow depth of field.
No text overlays.
```

### When you need a visual for a content slide
Use a dark or black scene background.
The object should be clearly readable on the dark background.
Always end the prompt with the STYLE REQUIREMENTS block above.

### Text slides
No generation needed. Just: black background #000000, white text, yellow accent #F5C518.

---

## CHECKLIST BEFORE PUBLISHING

- [ ] Does the cover stop the scroll within 1 second?
- [ ] Is there 1 or fewer thoughts per slide?
- [ ] Is the yellow accent present but not exceeding 20% of the text?
- [ ] Are text slides on a pure black background?
- [ ] No overloaded slides (more than 5 lines)?
- [ ] Final slide: a specific CTA, not "like and follow"?

---

## EXAMPLES OF STRONG COVERS

For this account (theme: relationships, intimacy, couples):
- Confident woman, slight smile or playful gaze
- Couple in a tender or dynamic interaction
- Silhouette or detail with intrigue

Best candidate from the archive: `photo_2026-03-20 20.30.00.jpeg`
(woman on stairs, white/beige background, takes a dark overlay perfectly)
