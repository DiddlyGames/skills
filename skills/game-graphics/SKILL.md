---
name: game-graphics
description: Make a 3D game look better by choosing the right graphics techniques, or write the prompt that asks for them. Covers PBR materials, surface imperfections, normal maps, weathering, edge wear, decals, HDRI lighting, contact shadows, ambient occlusion, bounce light, rim lighting, subsurface scattering, volumetric light, micro-bevels, panel seams, silhouette detail, procedural clutter, ACES tone mapping, depth fog, bloom, depth of field and anti-aliasing. Use when a 3D scene looks flat, fake, like plastic, empty or unfinished, when objects seem to float, when edges look jagged or flicker, or when someone asks for realistic or cinematic graphics. Works with any engine and includes Diddly SDK guidance.
license: MIT
---

# Make a 3D game look better

Look before you change anything. Take a screenshot at the size people play, and name the three things that hurt it most. Fix those. These techniques are a menu, and a picture with all of them is usually worse than one with the right four.

If the creator wants a prompt and not a build, give them the prompt: what, where, how much and what to leave alone.

## Settle the look first

Write two lines: the place and its light, and what the hero is made of and how old it is. Ask only if the project doesn't say. For a cartoon, paper, toy or neon look, use contact shadows, silhouette detail, rim lighting and fog, and skip scratches, dirt and lens effects unless asked.

## Choose by what is wrong

| The picture… | Try first | Then |
| --- | --- | --- |
| looks like plastic | HDRI lighting | PBR materials, surface imperfections |
| has things that float | contact shadows | ambient occlusion |
| has razor-sharp edges | micro-bevels | edge wear |
| is flat or murky | one strong key light with HDRI lighting | bounce light, tone mapping |
| loses the hero | rim lighting | depth fog, silhouette detail |
| is made of boxes | silhouette detail | micro-bevels |
| has no sense of size | panel seams | decals, procedural clutter |
| feels empty or brand new | procedural clutter | weathering |
| has no air | depth fog | volumetric light, subtle bloom |
| has dead-looking leaves, wax or skin | subsurface scattering | |
| has jagged edges, or sparkles as the camera moves | anti-aliasing | mipmaps, weaker normal maps, thicker lines |

## When to use each, and when not to

| Technique | Use it for | Leave it out when |
| --- | --- | --- |
| PBR materials | any lit scene with several materials. Metal is 0 or 1, and roughness does the work | the look is toon or unlit |
| Surface imperfections | glossy things near the camera. Vary roughness, hardly colour | the thing is small, far or meant to be new |
| Normal maps | relief too small to model | it should change the outline |
| Weathering | places with a past. Dust on top, streaks down, mud below | dirt would hide a colour players must read |
| Edge wear | painted things that get used. Broken patches, on some edges | the object is new or unpainted |
| Decals | giving a thing a job and a size | it puts small text over play, or copies a real brand |
| HDRI lighting | metal, glass, gloss and dead shaded sides | the look is unlit |
| Contact shadows | everything that touches a floor | nothing does |
| Ambient occlusion | parts that look stuck on. Darken ambient light only | parts move a lot and it is baked |
| Bounce light | strong light on a coloured floor | the floor is dark |
| Rim lighting | the hero against a busy or dark background | everything would get one |
| Subsurface scattering | thin or soft things lit from behind | the thing is hard or thick |
| Volumetric light | a gap the light comes through | shafts would cross the action |
| Micro-bevels | boxes and cylinders near the camera | there are hundreds, far away |
| Panel seams | big plain machine surfaces | lines would be thinner than a pixel |
| Silhouette detail | a hero you couldn't tell from its shadow | the outline already reads |
| Procedural clutter | an empty place people should have used | it could pass for a pickup or a hazard |
| ACES tone mapping | punchy contrast with very bright lights | exact colours matter. Use AgX or a neutral curve |
| Depth fog | long views and the edge of the world | players must spot far things |
| Subtle bloom | lamps, eyes, sparks | nothing gives off light |
| Depth of field | titles, wins, slow close-ups | players need to look around. It also costs the most |
| Anti-aliasing | stair-stepped outlines, and wires, seams or glints that flicker in motion | the look is pixel art, or the frame rate is already short |

## Add one at a time

1. Go in order: light, grounding, materials, shape, camera. A better material in bad light still looks bad.
2. Add one technique behind a switch. Take the same frame without and with it, at play size.
3. Keep it if the difference shows and the player, the danger and the goal still read at a glance. Otherwise remove it.
4. Check motion too. Fine normal maps shimmer, thin seams crawl, and shafts can hide a hazard. For jagged or flickering edges, go in this order and stop when it holds still: the engine’s own multisampling, then mipmaps and nothing thinner than a pixel, then blending each frame with the ones before. That last step smears anything that moves by itself unless its movement is followed too.
5. Measure on the weakest device you can reach. Bake what stands still. Say which devices you didn't test.

For example, a warehouse robot looks like orange plastic and seems to hover. Give it a warm low panel and a tall cool strip to reflect, then a soft dark patch under each foot. Look again. If the edges are still razor sharp, bevel the body by 3 percent. Stop there if it reads. Leave the seams for when the close-up needs them.

## Write the prompt

Replace style words with things someone could check in a still.

- Weak: “Make the robot realistic.”
- Better: “Low warm sun from the left, cool sky behind. Painted panels, bare steel and rubber must look like three materials. Chip the paint on the shoulder corners only. A soft contact shadow under each foot. Leave the walls calm. Show me the same frame before and after each change.”

## When targeting Diddly

Read the [3D graphics guide](https://diddly.com/kit/GRAPHICS.md) in the creator kit. It has code, a picture and the phone cost for every technique here, and a [scene to take apart](https://diddly.com/kit/graphics/look-lab.tgz). People can browse the [same techniques in pictures](https://diddly.com/3d-game-graphics). The [game contract](https://diddly.com/kit/CONTRACT.md) wins where they disagree.

- The SDK loads core three.js only. There is no `EffectComposer`, `RoundedBoxGeometry`, `DecalGeometry` or HDR file loader. Use `GT.three({ hdr })` for tone mapping and bloom, and `view.environment` for HDRI-style lighting.
- Tone mapping defaults to AgX. Ask for ACES with `hdr: { toneMapping: 'aces' }`. It can’t change once the view is made.
- The SDK smooths outlines by itself on screens below 2× density. Force it with `GT.three({ antialias: true })` only if steps still show, because it takes a lot of a phone’s memory. It does nothing for a render target of your own, so give that its own `samples`. Look Lab’s `smoothEdges` shows how to steady what still flickers.
- Don’t depend on shadow maps. They don’t run safely on every device, and the SDK may turn them off. Bake contact shadows and occlusion while loading, or use a soft blob under things that move.
- Stay under about 100 draw calls. Put repeated things in one `InstancedMesh`. Keep extra full-screen passes to one at most.
- Offer `diddly-preview` after each visible change, then run `diddly-qa` separately. Neither needs an account. Stop before uploading unless the creator approves that draft.
