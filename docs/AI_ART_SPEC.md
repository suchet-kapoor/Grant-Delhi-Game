# AI Art Spec: Grant-Delhi-Game

Status: Draft for review

## 1. Goal
Define how AI-generated images become the visual assets of the game (GTA-style, set in Delhi, theme: pollution, chaos, dirt, and contrast between posh and slum areas). This doc covers the art process, not the art itself.

## 2. Scope
In: style guide, asset list, prompt workflow, file/naming rules, review checklist.
Out: generating final art, game code, audio.

## 3. Art Direction
- **Look:** stylised top-down or isometric 2D (decision needed, see section 9). Gritty, hazy, warm-toned.
- **Mood:** smog, dust, crowds, noise, but with life: people roaming and happy.
- **Palette:** muted ochre, grey smog, rust, with pops of marigold orange and sari/auto-rickshaw green and yellow.
- **Contrast rule:** posh areas (wide roads, clean, trees, bungalows) vs slum areas (dense, narrow, cluttered, wires, garbage).
- **Haze:** a global smog overlay in code, so the art itself stays clean and reusable.

## 4. Asset List (v1)
| Group | Assets |
|---|---|
| Landmarks | India Gate, Jantar Mantar, Tihar Jail, Delhi University |
| Environment | Wide VIP road, slum lane, market street, flyover, trees, garbage piles |
| Vehicles | Auto-rickshaw, DTC bus, taxi, VIP convoy car, motorbike, cycle |
| Characters | Pedestrians (variants), vendors, police, VIP and escort, player |
| UI/FX | Smog overlay, dust particles, accident marker, VIP-stop sign, HUD icons |

## 5. Workflow
1. Write a **base style prompt** (section 6) and lock it.
2. For each asset, fill a prompt from the template and generate 4 to 8 variants.
3. Pick one, clean up (background removal, resize, palette check).
4. Save to `assets/` using the naming rule and log the prompt in `assets/PROMPTS.md`.
5. Review against the checklist (section 8).

## 6. Prompt Template
```
[ASSET], [VIEW: top-down | isometric | side], [AREA: posh | slum | mixed Delhi],
style: <locked base style>, hazy smog, warm muted palette,
plain/transparent background, consistent lighting from top-left,
no text, no logos, no real people's faces
```
Keep a fixed seed or reference image per asset group for consistency.

## 7. Files and Naming
```
assets/
  landmarks/  environment/  vehicles/  characters/  ui/
  PROMPTS.md          # prompt, tool, seed, date per asset
```
- Names: `group_name_variant_v01.png` (lowercase, snake_case).
- Format: PNG with transparency; sprites in power-of-two sizes (e.g. 64, 128, 256, 512 px).
- Optimise for web (Vercel deploy): keep each image small, target under 200 KB, use sprite atlases where possible.

## 8. Review Checklist
- [ ] Matches locked style and palette
- [ ] Reads clearly at in-game size
- [ ] No visible text, logos, or artifacts (extra limbs, warped faces)
- [ ] No real person likenesses; landmarks are recognisable but stylised
- [ ] Respectful portrayal of slum areas (no mockery)
- [ ] Prompt logged; licence terms of the tool allow commercial use

## 9. Open Questions (need your decision)
1. Camera view: top-down, isometric, or side-scroller?
2. Pixel art or painterly/vector?
3. Which generation tool(s)? (affects licence and consistency options)
4. Do we need animated sprites (walk cycles), or static images with code-driven movement?
5. Game engine or framework (Phaser, Three.js, plain canvas)? Affects asset sizes and formats.
