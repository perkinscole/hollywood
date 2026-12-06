# Module 05: Camera and technology

**Goal:** understand the handful of settings that produce a cinematic image, and choose equipment without overspending.

## The settings that matter

| Setting | Use | Why |
|---|---|---|
| Frame rate | 24 fps (23.976) | The motion cadence of cinema. Use 48, 60 or 120 fps only for slow motion |
| Shutter | 180 degrees, or about 1/50 s at 24 fps | Natural motion blur. Shutter speed is roughly one over twice the frame rate |
| Aperture | Chosen for depth of field | f/2–f/4 is a good working range. Wide open is hard to keep in focus |
| ISO | The camera's native or base ISO where possible | Cleanest image. Many cameras have two base ISOs; learn yours |
| White balance | Fixed manually (for example 5600K daylight, 3200K tungsten) | Auto white balance drifts mid-shot and ruins grading |
| Focus | Manual, or reliable face-tracking autofocus | Hunting focus looks amateur. Use focus peaking and punch-in to check |
| Picture profile | Log or a flat profile, in 10-bit if you will grade | Keeps highlights and shadows for colour work. See below |

Since shutter and frame rate are fixed, you control exposure with **aperture, ISO, light, and ND filters**. Outdoors in daylight you need a neutral-density filter (a variable ND is the practical choice) to keep 1/50 s at f/2.8.

## Exposure

- Use the **histogram**, **zebras**, or **false colour** rather than judging by the screen.
- Protect highlights. Clipped skin or windows cannot be recovered.
- For log footage, follow the maker's guidance for where skin tone and middle grey should sit. Many log profiles look best exposed a little brighter than the meter suggests.
- **Dark scenes are lit, not underexposed.** Shoot a properly exposed image with deep shadows and bring it down in the grade. Underexposed footage turns to noise. This matters most for horror.

## Log, 10-bit and codecs

- **8-bit** footage has 256 levels per channel and breaks up (banding, blotchy skin) when pushed in the grade. Shoot a finished-looking profile if you only have 8-bit.
- **10-bit** has 1,024 levels and is what makes log usable.
- **Log** is a flat, grey-looking encoding that preserves dynamic range. It needs a conversion to Rec.709 in post (Module 12).
- **RAW** formats give the most flexibility and the largest files. Useful for VFX and heavy grades; not required.
- Record in 4K if you can. It gives room to reframe and stabilise, and it helps on upload (Module 13).

## Lenses and filters

- Two or three **fast primes** (for example 24mm, 35mm and 50mm or 85mm equivalents) will cover almost any short. Cheap manual and vintage lenses are fine and often have more character.
- A **variable ND** filter, as above.
- A light **diffusion or mist filter** (1/8 or 1/4 strength) softens digital sharpness and makes light sources glow. It is one of the cheapest ways to take the "video" edge off.
- **Anamorphic** lenses give oval bokeh and horizontal flares. Lovely, optional, and a distraction until the basics are solid.

## Support

1. A tripod with a fluid head. First purchase.
2. A slider or a small gimbal for push-ins and follows.
3. Handheld: add weight and a third point of contact (a strap or shoulder) to remove micro-jitter.

## Cameras by budget

Models change every year; the categories do not. See [gear by budget](../resources/gear-by-budget.md).

- **A recent phone.** Flagship phones record 10-bit log (for example Apple Log on iPhone Pro models) and the free Blackmagic Camera app gives manual control of shutter, ISO, white balance and focus. Lock everything, add an ND filter and light well. Sean Baker's *Tangerine* (2015) was shot on iPhones.
- **An entry mirrorless or cinema camera** with 10-bit log, such as the Sony FX30 or a6700, Fujifilm X-S20, Panasonic S5 II or Blackmagic Pocket Cinema Camera line. This is the best value tier.
- **Full-frame cinema-style bodies** such as the Sony FX3. Gareth Edwards shot the studio feature *The Creator* (2023) on one. Above this tier, camera choice stops being what limits your image.

What does limit your image, in order: lighting, production design and location, lens choice, operator skill, then the camera body.

## The post-production computer

- Any recent computer with a dedicated GPU or Apple silicon will edit 4K.
- If playback stutters, generate **proxies** or optimised media (smaller editing copies). Every editor has a one-click workflow for this.
- Storage: fast external SSDs for working media, and **two backups in separate places**. Copy cards on the day of the shoot and verify before formatting.

## Software

| Job | Free or cheap | Notes |
|---|---|---|
| Edit, colour, sound, compositing | **DaVinci Resolve** (free version) | A complete post suite: Cut and Edit pages, Fusion for VFX, Fairlight for audio, the Color page. The paid Studio version adds noise reduction, extra codec support and AI tools |
| 3D and CG | **Blender** (free) | Modelling, animation, camera tracking, rendering |
| Compositing and motion graphics | Fusion (inside Resolve), After Effects (subscription) | |
| Real-time worlds | Unreal Engine | Free for most film use; steep learning curve |
| Audio repair | iZotope RX Elements, or Fairlight's built-in tools | |

This course assumes Resolve and Blender because they are free and used professionally. Everything transfers to Premiere Pro or Final Cut.

## Films for this module

| Film | Study it for |
|---|---|
| **Tangerine** (Sean Baker, 2015, feature) | A phone used for its strengths: mobility, wide lenses, saturated colour |
| **The Backrooms (Found Footage)** (Kane Parsons, 2022, ~9 min) | A deliberate *low*-quality look (VHS camcorder) used as style and as cover for the CG |
| **The Creator** (Gareth Edwards, 2023, feature) | A small camera, natural locations and a tiny crew footprint on a large film |
| **Primer** (Shane Carruth, 2004, feature) | Made for a reported few thousand dollars on 16mm. Proof that an idea outranks equipment |

## Drills

1. **Lock it down.** Set your camera fully manual: 24 fps, 1/50, fixed white balance, base ISO. Shoot indoors and outdoors and get correct exposure using only aperture, ND and light.
2. **Lens test.** Shoot the same face at 24mm, 50mm and 85mm equivalents, keeping the face the same size in frame by moving the camera. Compare the face and the background.
3. **Log test.** Shoot one scene in a standard profile and in log. Grade both. Find where the standard one breaks.
