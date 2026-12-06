# Module 09: Digital visual effects

**Goal:** plan, shoot and finish a small number of digital effects shots that hold up.

## The mindset

1. **Fewer, better shots.** Three convincing effects shots beat thirty weak ones. One bad shot damages trust in the whole film.
2. **The shot is designed around the effect's limits.** Keep it short, dark, moving or partly obscured. Professionals do this too.
3. **VFX starts on set.** Most failed shots fail because of how the plate was filmed.
4. **Integration is the craft.** Anyone can put an element on top of footage. Matching light, colour, focus, grain and motion is what makes it sit in the picture.

## The ladder of difficulty

Start at the top and climb only as far as the story needs.

| Level | Technique | Examples |
|---|---|---|
| 1 | **Clean-up and paint** | Removing a boom, a logo, a light switch, a modern sign |
| 2 | **Split screens and masks** on locked-off shots | Clones, appearances, combining the best halves of two takes |
| 3 | **Stock element compositing** | Muzzle flashes, smoke, sparks, dust, rain, blood hits, fire |
| 4 | **Screen replacement and 2D tracking** | Phone and monitor screens, signs, posters, sci-fi interfaces |
| 5 | **Sky replacement and set extension** | A second moon, a distant city, a ship in the sky, added floors on a building |
| 6 | **Keying** (green or blue screen) | Windows, cockpit views, actors in impossible places |
| 7 | **3D camera tracking with CG objects** | A robot in the street, a hovering drone, a creature |
| 8 | **Full CG shots and environments** | Space exteriors, alien landscapes |
| 9 | **CG characters and digital humans** | Avoid until you have years of practice |

Levels 1–5 cover most of what an audience notices as production value.

## Shooting for VFX

- **Lock off when you can.** A tripod shot removes the need for tracking.
- **If the camera moves,** give the tracker something to hold: high-contrast detail or small tracking markers, with parallax between near and far objects. Avoid heavy motion blur and rolling shutter; use a faster shutter for plates that will be tracked.
- **Shoot a clean plate** of every setup.
- **Record data:** lens focal length, camera height and tilt, distance to subject, sensor size. Write it on the slate.
- **Capture the lighting.** Photograph a grey ball and a chrome ball (a painted ball and a garden gazing ball will do) in the shot's light. Shoot a 360-degree photo or bracketed panorama to use as an HDRI for lighting CG.
- **Use real interactive light.** If a glowing thing will be added, shine a real light of that colour on the actors.
- **Shoot your own elements.** Dust thrown in front of black cloth, smoke, water splashes, sparks, at a high frame rate. Real elements composite better than generated ones.
- **Higher quality plates.** 10-bit or RAW, low ISO, sharp. Add softness and grain back afterwards.

## Green screen without tears

- Light the screen **evenly** and separately from the actor.
- Keep the actor **2–3 metres from the screen** to limit green spill.
- Light the actor to match the background they will be placed into: direction, hardness, colour.
- Use a faster shutter to reduce motion blur on edges; avoid fine flyaway hair and green or reflective costume.
- Often you do not need it. Rotoscoping tools have improved a great deal, and for a short shot a dark or plain background is enough.

## Compositing: the integration checklist

For every element you add, match these, in order:

1. **Black level and contrast.** The darkest part of the element should match the darkest nearby part of the plate. Distance and haze lift the blacks.
2. **Colour.** Match the white point and the tint of the shadows.
3. **Light direction and hardness.**
4. **Focus and depth of field.** Blur to match what is at that distance.
5. **Motion blur.**
6. **Edges.** Soften them slightly and let background light wrap around.
7. **Lens characteristics.** Distortion, chromatic aberration, glow around bright areas.
8. **Grain.** Remove grain from nothing; add matching grain to everything you added.
9. **Interaction.** Shadows, reflections, light cast on the surroundings, dust kicked up. Missing contact shadows are the most common giveaway.

Then view the shot small, in context, at speed. If your eye goes to the effect, keep working.

## Tools

| Tool | Use |
|---|---|
| **Fusion** (inside DaVinci Resolve) | Node-based compositing, tracking, keying, paint. Free |
| **Blender** | 3D modelling, camera tracking, rendering, simulations. Free |
| **After Effects** | Layer-based compositing and motion graphics. Huge tutorial base |
| **Unreal Engine** | Real-time environments and virtual backgrounds |
| Element libraries | ActionVFX and ProductionCrate offer some free elements; check each licence |
| HDRIs, textures, models | Poly Haven (public-domain assets) |

Learning sources: Blender Guru for fundamentals; Ian Hubert's short "lazy tutorials" for fast, practical environment tricks; Video Copilot for classic After Effects compositing; Corridor Crew's "VFX Artists React" for training your eye.

## CG integration in Blender, in outline

1. Track the camera from your plate (or use a locked-off shot).
2. Set the scene scale and the ground plane.
3. Light with your HDRI plus a matched key light.
4. Add a **shadow catcher** plane where the ground is.
5. Render the object and its shadow in separate passes.
6. Composite using the integration checklist.

## Generative AI tools

Machine-learning tools are now part of ordinary post-production: rotoscoping and masking, noise reduction, upscaling, object removal, voice clean-up, depth maps. Text-to-video and image-to-video generators can also produce elements, backgrounds and previsualisation.

Guidance for this course:

- Use AI freely for the **laborious** tasks (roto, clean-up, tracking assistance, denoise).
- Treat generated imagery as an **element** to be composited and integrated, with the same checklist as anything else. Unintegrated generated shots stand out.
- Do not clone a real person's face or voice without consent.
- Check the licence terms of each tool for commercial and monetised use.
- **YouTube requires you to disclose** realistic altered or synthetic content when you upload. Tick the box where it applies.
- Your taste, story and direction are what the course is building. Tools do not supply those.

## Films for this module

| Film | Study it for |
|---|---|
| **Alive in Joburg** (Neill Blomkamp, 2005, ~6 min) | CG placed into handheld documentary footage. The rough camera style sells the effects. It became *District 9* |
| **Ataque de Pánico! (Panic Attack!)** (Fede Álvarez, 2009, ~5 min) | City-scale destruction on a reported budget of a few hundred dollars. It got him a Hollywood deal |
| **The Backrooms (Found Footage)** (Kane Parsons, 2022) | Fully CG environments made in Blender by a teenager, hidden behind a VHS look |
| **Sight** (Eran May-raz and Daniel Lazo, 2012, ~8 min) | Interface graphics as the main effect; a student graduation film |
| **Rakka** and **Zygote** (Oats Studios, 2017) | High-end work to aim at. Oats released behind-the-scenes material and some assets |
| **Tears of Steel** (Blender Foundation, 2012, ~12 min) | An open project: the footage and production files were published for people to practise on |
| **FTL** (Adam Stern, 2017, ~15 min) | Space sequences made by a small VFX team |
| Feature: **Monsters** (Gareth Edwards, 2010) | The director did the effects himself on a laptop, adding signs, wreckage and creatures to real travel footage |
| Feature: **Godzilla Minus One** (2023) | An Oscar for visual effects with a team of about 35 |
| Feature: **Everything Everywhere All at Once** (2022) | Most effects by a handful of largely self-taught artists |

## Drills

1. **Paint out.** Remove a light switch from a locked-off wall shot, then from a handheld one.
2. **Screen replacement.** Track new content onto a phone held in a moving hand. Add reflections and a slight glow.
3. **Element comp.** Add smoke or sparks to a shot and take it through all nine integration steps.
4. **Second moon.** Add something to the sky of a moving exterior shot.
5. **CG object.** Put a simple Blender object on a table in a tracked shot with a matching shadow.

## Assignment

For the sci-fi short: storyboard your three VFX shots, test each one **before** the main shoot using stand-in footage, and revise the shot design based on what fails.
