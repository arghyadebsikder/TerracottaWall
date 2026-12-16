# Plan: an endless "picture inside itself" website

Reference: the **Droste** artifact (https://claude.ai/artifact/RjZStie469yP8BUZGKAiUY)
Result: **one file, `index.html`**. No frameworks, no build step, no other files to upload.

## 1. What the reference does

- The screen shows a tiled wall. On the wall hangs a framed picture of the same wall, which holds the same picture, and so on forever.
- The whole thing is twisted into a spiral, so each copy turns as it shrinks.
- **Scroll** falls into the picture. It never ends and never jumps.
- **Type** on the long tile and the words change in every copy at once.
- **Click a tile** and it repaints itself, with a ripple and a soft chime.
- **Drag the slider** to unwind the spiral into a plain nested picture. Between whole turns, a gold seam covers the join.
- Each copy sits in a different time of day: noon, golden hour, dusk, night with a lamp, first light.
- A brass plate counts how deep you are.

## 2. What we keep and what we change

| Part | Reference | Ours |
|---|---|---|
| Endless spiral zoom | Yes | **Keep** |
| Type once, changes everywhere | Yes | **Keep** |
| Click a tile to repaint it | Yes | **Keep** |
| Unwind slider | Yes | **Keep** |
| Different light in each copy | Yes | **Keep** |
| Sound | Yes | **Keep**, and add a mute button |
| Artwork | Blue-and-white Dutch tiles | **New:** our own theme and drawings (section 3) |
| Real content | Only a demo | **New:** your title, text and links on the wall |
| Phones, Safari, Firefox | Shows a video instead | **New:** the real thing runs there too (section 4) |
| File size | 3.1 MB, mostly that video | **Target: under 300 KB** |

All code, drawings and text are written new. Nothing is copied from the reference file.

## 3. Look

**Default theme: Bengal terracotta.** A wall of carved, fired-clay plaques, like the old temple walls of Bengal. It is still a tile wall, so the effect works just as well, but it is clearly your own site.

- **Wall:** square clay plaques, each slightly different in colour and tilt, with dark joints
- **Plaque drawings (12):** lotus, river boat, fish, peacock, elephant, horse, conch, palm tree, drum, sun, vine, star pattern
- **Two large panels:** a river scene on the left, a lotus pond on the right
- **Frame:** dark carved wood with a thin brass inner edge
- **Text:** looks carved into one long plaque
- **Colours:** clay `#B5532F`, deep brick `#6E2C1B`, pale dust `#E3B98F`, brass `#C9973F`, night indigo `#1B2146`
- **Light:** low sun from one side, so the carving throws real-looking shadows

Other themes that fit the same engine:
- **Blue-and-white tiles:** closest to the reference, with our own drawings
- **Nakshi kantha:** an embroidered quilt where the pictures are stitched
- **Circuit board:** chips, traces and glowing LEDs

Changing the theme only changes the artwork part (build step 3).

## 4. The main technical choice

The reference depends on **HTML-in-Canvas**, a new browser feature that is missing from Safari and Firefox. The reference also blocks phones on purpose.

**We will not use it.** Instead:

1. Draw the wall on a normal hidden canvas (tiles, frame, text, slider).
2. Send that picture to the graphics card as a texture.
3. A small graphics program (a WebGL2 shader) bends it into the endless spiral.
4. When someone clicks, run the same maths backwards to find which tile, button or letter they hit.
5. Keep real but invisible HTML controls (text box, slider, links) for the keyboard, phone typing and screen readers.

**The cost:** we must draw the text cursor ourselves, and selecting text with the mouse will be simpler than in the reference.

### The maths, for whoever builds it

- Each copy is `1/S` the size of the one around it. Start with `S = 2.2`, and let `L = ln(S)`.
- Take a screen point relative to the zoom centre, as distance `r` and angle `θ`.
- `z = (1 - i·wind·L/2π) · (ln r + iθ) - t·L`, then `page point = e^z`
- Multiply or divide by `S` until the point lands on the page but outside the inner frame.
- `t` is the scroll depth. Going from `t` to `t + 1` gives the same picture, so the loop has no visible jump.
- `wind` is the slider, 0 to 2. Whole numbers join perfectly. Values in between leave a cut, which the seam covers.

## 5. What is inside `index.html`

Clearly labelled sections, in this order:

1. `SETTINGS`: title, wall text, links, colours, sound on/off. **The only part you need to edit.**
2. `STYLES`
3. `HTML`: invisible controls and the "not supported" message
4. `ARTWORK`: draws the plaques, panels and frame
5. `WALL LAYOUT`: places everything for wide and tall screens
6. `SPIRAL`: the shader and the maths above
7. `INPUT`: wheel, touch, keyboard, clicks, typing
8. `SOUND`: made in code, no audio files
9. `START`

A short `CLAUDE.md` sits next to it as notes for Claude. It is not part of the website and does not get uploaded.

## 6. Controls

| Action | Computer | Phone |
|---|---|---|
| Fall in / come out | Mouse wheel, arrow keys | Swipe up / down, pinch |
| Repaint a plaque | Click | Tap |
| Change the words | Click the long plaque, type | Tap it, keyboard opens |
| Unwind | Drag the slider | Drag the slider |
| Open a link | Click its brass plate | Tap its brass plate |
| Mute | Button in the corner, or `M` | Button in the corner |

## 7. Build steps

Each step ends with something you can open and check. Start a fresh chat for each step and attach `PLAN.md` and the current `index.html`. This keeps token use low.

| # | Step | Done when |
|---|---|---|
| 1 | **Spiral engine** with plain numbered squares | Scrolling 20 levels in and out shows no jump or gap |
| 2 | **Clicks and slider** | The clicked square lights up in every copy, at any depth and any wind |
| 3 | **Artwork**: plaques, panels, frame | It looks finished as a still picture |
| 4 | **Text and links** | Typing changes every copy; links open |
| 5 | **Light, seam, ripple, sound** | Five times of day blend smoothly; mute works |
| 6 | **Phones and speed** | All controls work by touch; drawing quality drops by itself on slow devices |
| 7 | **Final check** | Everything in section 8 passes |

Use the stronger model for steps 1, 2 and 3. A lighter one is enough for the rest.

## 8. Final checklist

- [ ] Opens by double-clicking the file, with no internet
- [ ] Works in Chrome, Edge, Firefox and Safari
- [ ] Works on Android and iPhone, upright and sideways
- [ ] About 60 frames per second on a normal laptop, 30 or more on a mid-range phone
- [ ] File is under 300 KB
- [ ] Everything can be reached with the keyboard
- [ ] People who turn on "reduce motion" get a still start and gentle movement
- [ ] If WebGL2 is missing, the title, text and links still show as a normal page
- [ ] No sound plays before the first click

## 9. Risks

| Risk | What we do |
|---|---|
| Text looks blurry up close | Draw the wall at up to 2x size; redraw it sharp when movement stops |
| Slow on cheap phones | Lower the drawing resolution automatically; skip fine surface detail |
| Phone keyboard resizes the screen | Freeze the layout while typing |
| Artwork takes the longest | Get 4 plaques right first, then add the other 8 |

## 10. Decisions for you

1. **Theme:** Bengal terracotta, unless you pick another from section 3.
2. **Purpose:** what is the site for? Until you say, it is an art piece with a title, one line of text and up to 3 links.
3. **Wall text:** the first sentence people see. Placeholder: "Write here. Every wall will change."
