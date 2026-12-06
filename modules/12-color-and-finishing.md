# Module 12: Colour and finishing

**Goal:** correct, match and grade your footage, and deliver a clean master.

## Two stages

1. **Correction:** make every shot technically right and make shots in a scene match each other.
2. **Grading:** give the film a look that serves the story.

A consistent, modest grade looks more professional than a dramatic one that varies from shot to shot. Matching matters more than the look.

## Set up before you touch a wheel

- Work with **scopes**, not just your eyes. Learn the waveform (brightness), the RGB parade (colour balance) and the vectorscope (hue and saturation, including the skin-tone line).
- If you shot log, convert it to Rec.709 properly with a **colour space transform** or the camera maker's official conversion, not a random creative LUT. In Resolve, a colour-managed project or a Color Space Transform node does this.
- Grade in a dim room with neutral surroundings. Set your monitor to a standard mode and turn off any "vivid" or night-shift setting.

## Order of operations

Use a separate node (or layer) for each step so that you can adjust any of them later.

1. **Noise reduction**, if needed, first.
2. **Exposure and contrast.** Set black point, white point and midtones.
3. **White balance.** Make neutrals neutral.
4. **Saturation.**
5. **Shot matching.** Compare each shot to a hero shot of the scene using split-screen stills and scopes.
6. **Secondaries.** Adjust one thing: skin, sky, a costume colour. Use masks ("power windows") to brighten a face, darken a corner or draw the eye.
7. **The look.** Colour contrast between shadows and highlights, a contrast curve, a film-emulation step.
8. **Texture.** Grain, halation or glow, a slight vignette.

## Protect skin

Skin tones fall along one line on the vectorscope regardless of ethnicity. If skin looks right, viewers accept almost any look around it. When you push shadows towards teal or green, check that faces have not followed.

## Building a look

- **Colour contrast.** Warm skin against cool shadows is common because the two sit opposite each other on the colour wheel. It is one option.
- **Limited palette.** The look begins in production design and lighting. A grade cannot add a palette that is not in front of the lens.
- **Contrast curve.** A gentle S-curve with soft highlight roll-off looks filmic. Harsh clipped highlights look like video.
- **Black level.** Slightly lifted, tinted blacks feel soft or nostalgic. True deep blacks feel hard and modern. For dark films, keep some detail in the shadows: streaming compression turns near-black areas into blocks.
- **Genre starting points**, to be broken:
  - Horror: lower saturation, cool or sickly green-yellow shadows, deep but readable blacks, one accent colour (often red).
  - Sci-fi: clean and cool with strong colour accents from practical sources; or dusty and warm for "used future" worlds.
  - Drama: natural skin, gentle contrast, a palette tied to the character's state.
- **Reference.** Put a still from a film you admire beside your shot and match the contrast and palette by scope.

## Texture and the "film look"

What people call the film look is mostly several small things together:

- 24 fps with a 180-degree shutter
- Controlled highlights with a soft roll-off
- Considered lighting and palette
- Slightly reduced digital sharpness (mist filter or a little softening in post)
- Subtle halation or glow around bright sources
- **Film grain**, which also helps hide banding in dark gradients after compression
- A deliberate aspect ratio

Add each of these lightly. If a viewer can name the effect, it is too strong.

## Finishing

- **Titles.** One clean typeface, small, well spaced. Hold a title long enough to read it twice. Keep text inside the title-safe area.
- **Credits.** Short. Thank everyone. Credit music and effects licences as required.
- **Aspect ratio.** If you framed for 2.39:1, set the timeline to that shape (for example 3840 x 1608) instead of adding black bars. YouTube fits its player to the video.
- **Quality control.** Watch the final export from start to finish, on a different device, before you upload. Look for flash frames, missing audio, sync drift, spelling mistakes and effects shots that did not render.

## The master and the upload file

Make two exports:

1. **Archive master:** a high-quality intermediate codec (ProRes 422 HQ or DNxHR HQX), full resolution, uncompressed audio. Keep it for ever.
2. **YouTube upload:** you can upload the master itself (YouTube accepts ProRes), or a high-bitrate H.264 or H.265 file. Settings: 23.976 fps to match the timeline, progressive, Rec.709, 48 kHz stereo AAC at 320 kbps or better.

**Upload in 4K even if you shot in 1080p.** YouTube gives higher-resolution uploads more bitrate and a more efficient codec, and the difference shows most in dark scenes and grain. Upscale a 1080p timeline to 2160p on export.

**Gamma shift.** Exports sometimes look washed out or too dark on other players, particularly files made on a Mac. If yours does, look up your editor's Rec.709 gamma tagging settings (in Resolve, the timeline and output colour space and gamma tags) and test with a short unlisted upload.

## Films for this module

| Film | Study it for |
|---|---|
| **Portrait of God** (2022) | How dark a streaming image can go and still read |
| **Rakka** (Oats Studios, 2017) | Desaturated, gritty, documentary-style sci-fi |
| **Prospect** (short, 2014) | Organic colour and texture; sci-fi that looks shot on film |
| **The Neighbors' Window** (2019) | Natural skin and warm interiors |
| Feature: **Ex Machina** (2014), **It Follows** (2014), **Moon** (2009) | Three distinct, restrained looks on modest budgets |

Channels: Cullen Kelly and Darren Mostyn for Resolve colour workflow; Casey Faris for Resolve in general.

## Drills

1. **Match.** Take three shots of one scene filmed at different exposures and white balances and make them match by scope.
2. **Three looks.** Grade one shot as horror, as sci-fi and as naturalistic drama, keeping skin believable in each.
3. **Compression test.** Upload a dark, grainy 20-second clip as unlisted at 1080p and at 2160p. Compare them on YouTube.

## Assignment

Grade the sci-fi short. Deliver an archive master and an upload file, and complete a full quality-control viewing.
