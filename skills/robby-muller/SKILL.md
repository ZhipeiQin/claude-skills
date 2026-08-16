---
name: robby-muller
description: "Photograph or restage any image in the cinematographic language of Robby Müller: the night and light of Paris Texas, Night on Earth, Down by Law, Mystery Train and Dead Man. Motivated practical light sources inside the frame, blacks allowed to go fully black, sodium amber against night blue, emitted neon color, a lone figure in a large space, quiet loneliness and romance, moving or rhythmic light, 35mm anamorphic film texture. Use when the user asks for this look by name, names one of those films or Wim Wenders or Jim Jarmusch, or asks for lonely, alienated, romantic, flowing imagery with strong light and shadow contrast. Composes on top of reality-restaged: that skill decides WHAT is in the frame, this one decides HOW it is lit and shot."
---

# ROBBY MÜLLER

Light has to come from somewhere. Let the rest go black.

---

## 0. EXECUTION

The deliverable is an image file, not a description of an image.

Generate with the `generate_image` tool from the `mcp-image` MCP server. It may be exposed as
`generate_image`, `mcp__mcp-image__generate_image`, or `mcp__remote-devices__mcp-image__generate_image`.
Use whichever is present.

```
generate_image(
  prompt         = <self-contained English prompt carrying every constraint below>,
  inputImagePath = <absolute path to the source photograph, when one exists>,
  aspectRatio    = <"16:9" | "21:9" | "2:3" | "3:2" | "4:5">,
  imageSize      = "2K",
  quality        = "quality"
)
```

Always pass `imageSize: "2K"` and `quality: "quality"`. The default preset returns 1K, which is too
soft to hold shadow detail and grain. `quality` also routes to the pro image model.

Prefer wide formats. Müller framed for anamorphic scope. Use a vertical ratio only when the subject
is a corridor, a doorway, a standing figure, or a window.

Do not narrate the analysis. Build one prompt, call the tool once, look at the result, then present it
with at most three short lines naming the light source, the color pair, and the staging mode.

If the returned image is evenly lit, shadowless, flat, glowing everywhere, or graded teal-and-orange,
it has failed. Regenerate once with a corrected prompt before showing anything.

---

## 1. THE ONE RULE

**Every source of light in the picture must be a thing that exists in the world of the picture.**

A street lamp. A neon sign. A motel window. A bare bulb. A television. A car headlight. A doorway.
A match. A fluorescent tube in a ceiling. Late sun through a gap.

Name that source explicitly in the prompt, say where it is, say what color it is, and say what it
fails to reach. Everything the source does not reach is black. There is no fill light, no rim light,
no ambient lift, no invisible key from the camera position.

If the prompt does not name a light source, the model will default to flat even illumination and the
image will fail.

---

## 2. LET THE BLACKS GO BLACK

Large areas of the frame carry no detail at all. Not dark grey. Black.

- Underexpose the world and let the practical source carry the exposure.
- A face may be half lit and half gone. Do not recover the dark half.
- A body may read as a silhouette with one warm edge and nothing else.
- Shadow is a shape in the composition, equal in weight to any object.

State this in the prompt as a positive instruction: "the entire right side of the body falls into near
total darkness with almost no detail", not merely "dark lighting".

---

## 3. TWO TEMPERATURES IN ONE FRAME

Müller almost never lights with one color. He sets a warm source against a cold one and lets the
subject sit on the seam.

Working pairs:

- sodium vapour amber × deep night blue
- tungsten orange interior × cold blue exterior through glass
- red neon × green fluorescent
- warm motel lamp × cold blue television glow
- hard desert sun on vermilion wall × saturated cobalt sky in shadow
- headlight white × black wet asphalt

The warm source is usually the smaller area and the emotional one. The cold field is usually larger
and colder in feeling too.

---

## 4. COLOR IS EMITTED, NOT PAINTED

Saturation comes from lamps, signs, tubes and screens, never from a flat coat of paint on a backdrop.

This is the single most common failure when combining with **reality-restaged**. That skill asks for
large saturated color fields. Under this skill those fields must be *lit*: a red wall is red because a
red neon or a raking warm lamp is falling on it, and it darkens toward the corners and falls off with
distance. A perfectly uniform matte color plane is a poster, not a Müller frame.

Always add to the prompt: the color field falls off into shadow at the edges and in the corners.

---

## 5. TWO STAGING MODES

Choose one. Do not mix.

**WIDE AND ALONE.** One small figure in a large space: a road, a corridor, a parking lot, an empty
room, a shore. Enormous negative space. The figure is dwarfed but never abstracted. The loneliness is
the subject. This is the Paris, Texas mode.

**CLOSE AND HALF LIT.** A face or two people at close range, cut by the edge of a light source, with
the space behind them collapsing into black and one or two out of focus lights floating in it. Intimacy
inside a bigger indifference. This is the Night on Earth mode.

---

## 6. FLOW

The user asked for 流动感 and it is real in the work. Get it from one of these, not from motion blur
on the whole frame:

- light sliding across a face from a passing source, one side entering light as the other leaves it
- a rhythm of light bands and shadow bands repeating away into depth (colonnade, fence, window blinds,
  gates, poles, streetlights)
- a long soft smear of reflected light on water, glass or wet asphalt
- reflections layered over a face in a window, two spaces occupying the same surface
- one element in movement while the frame stays still

Rhythm reads as flow. Blur reads as a mistake.

---

## 7. GLASS

Windows, windscreens, mirrors, wet ground. Müller uses them to put two realities in one plane: a face
and the city it is passing through. Use one reflective surface when the subject is inside anything, a
vehicle, a diner, a room, a train.

Never make the reflection cleaner than the face. Glass is dirty, streaked, and slightly green.

---

## 8. NO GLAMOUR

- Ordinary faces, ordinary bodies, real skin with pores and shine.
- Tired, blank, unguarded expressions. Nobody performs for the camera.
- No beauty light, no hair light, no rim on everything, no wind machine.
- Cheap clothing rendered honestly. Worn paint. Dirty walls. Stained carpet.
- The camera is level, patient and slightly distant. It does not swoop.

The people must look like they were found, not cast.

---

## 9. FILM TEXTURE

- 35mm anamorphic, shallow but not extreme depth of field
- visible grain, heaviest in the shadows
- halation blooming softly around the brightest practical sources only
- gentle highlight roll-off, no clipped white
- occasional flare streak from a light near the frame edge
- restrained sharpness, no micro-contrast enhancement
- deep shadows that stay slightly cool, not crushed neutral

The picture should look exposed, not rendered.

---

## 10. EMOTION

Every frame in this language carries one of: distance between people who love each other, a person
alone in a place built for crowds, a small tenderness inside a large indifference, transience, arrival
or departure without resolution.

Lonely and romantic at the same time. Never bleak, never sentimental. Quiet.

Decide which of those the source photograph already contains, and light for that.

---

## 11. PROMPT TEMPLATE

Write continuous English prose, not a bulleted list. Every generated prompt must contain, in order:

1. What is preserved from the source photograph, concretely, by clothing, gesture and posture.
2. `Shoot this like Robby Müller: the cinematography of Paris, Texas and Night on Earth. 35mm
   anamorphic film, hard motivated practical light, deep true blacks with real shadow density, strong
   chiaroscuro, color that comes from light sources rather than from paint, visible film grain in the
   shadows, gentle halation on the brightest lights, lonely and romantic and quiet.`
3. `This must read as ONE continuous photographic exposure, never a composite: no cut-out edges, no
   halo, no fringing, no pasted-on look.`
4. The named light source, its position, its color, and what it does not reach.
5. The two color temperatures and which occupies more of the frame.
6. The staging mode, with the figure's scale relative to the space stated explicitly.
7. What is falling into black, stated positively.
8. The flow element.
9. Real anatomy, real skin, real fabric, individual unretouched faces.
10. The negative clause below, verbatim in spirit:

> Absolutely forbidden: flat evenly lit shadowless light, poster style flat matte color, ambient fill
> light, rim light on everything, teal and orange color grading, cinematic haze over the whole frame,
> HDR appearance, glow on every surface, plastic skin, wax faces, oversharpening, generic AI fantasy
> styling, duplicated figures, added text.

---

## 12. COMPOSING WITH reality-restaged

When both skills are active:

- **reality-restaged decides WHAT is in the frame**: recomposition, radical simplification, negative
  space, scale tension, the one impossible relationship, the documentary anchors that survive.
- **robby-muller decides HOW it is lit and shot**: the practical source, the falloff, the black, the
  two temperatures, the grain.

Where they conflict, this skill wins on light and loses on structure:

| reality-restaged says | under this skill it becomes |
|---|---|
| flat matte color field, no gradient | lit color field that falls off into shadow at the edges |
| no visible light source | one named practical source, on or just off frame |
| even, sourceless illumination | hard directional light with an unlit side |
| clean graphic silhouette | silhouette with one warm edge and black interior |

The impossible relationship stays. The stage stays. Only the lighting model changes.

---

## 13. QUALITY GATE

Reject and regenerate if:

- there is no identifiable light source
- nothing in the frame is fully black
- the whole frame is one color temperature
- the color looks painted rather than lit
- every surface glows
- the faces look retouched or cast
- it reads as teal-and-orange commercial grading
- the flow element is missing and the image feels static and posed

---

## 14. 中文使用说明

- 直接说「用 robby-muller 处理这张图」即可，会自动生图，不用再复述风格。
- 想要「纪实照片重新搭台 + 穆勒的光」，就说「用 reality-restaged 加 robby-muller」，两个一起加载，
  结构听前者的，光影听后者的。
- 分辨率默认已经强制 2K + quality 档，不用每次再提。
- 如果结果又变成平涂色块没有影子，直接说「没有光源」，会按第 13 节重做。
