---
name: retro-environments
description: Build, expand, refine, and review game environments, levels, maps, 3D models, props, materials, vegetation, lighting, and rendering in a grounded Puppet Combo-inspired retro 3D aesthetic. Use when implementing or designing environmental content, including ordinary, peaceful, nostalgic, liminal, surreal, and horror spaces. Prioritize fast, modular production, coherent art direction, and playable environments over unnecessary detail or visual effects.
---

# Retro Environments

Create convincing places with the visual economy of late-1990s and early-2000s 3D games: simplified geometry, low-resolution surface imagery, restrained color, and atmospheric lighting. The target is grounded retro realism, not cartoon low poly, modern photorealism, or obligatory horror.

The environment should still look convincing with all retro post-processing disabled. Rendering effects enhance an already coherent scene; they do not create it.

## 1. Start from the project

- Inspect the current engine, scene hierarchy, units, player dimensions, camera, rendering pipeline, asset library, materials, and level-building conventions before changing anything relevant.
- Reuse existing assets and tools where they satisfy the visual target. Keep naming, file formats, resource ownership, and import settings consistent with the project.
- Preserve gameplay, collision, navigation, interaction, streaming, and level-transition contracts unless the task explicitly changes them. In worlds with different rules, separate shared visual assets from dimension-specific behavior.
- Determine the intended place, player route, mood, and scale from the task. Do not assume horror, nighttime, abandonment, fog, or decay.
- Use `references/visual-guide.md` and the accompanying images when available. The written rules below remain usable without them. The references are for visual analysis, not textures or assets to import into the game.
- Implement directly when project tools permit. Do not stop at a moodboard, asset list, or design proposal unless requested. Do not claim a scene is built or tested when tools cannot perform that work.

## 2. Visual identity

- Favor believable everyday forms and materials with limited geometric complexity: brick apartment blocks, timber cabins, parking lots, tiled corridors, small stores, institutional interiors, and other recognizable spaces.
- Use substantial silhouettes, readable openings, simple rooflines, plausible furniture, and large uninterrupted surfaces. Avoid excessive bevels, subdivisions, ornamental greebles, and ultra-clean stylized primitives.
- Derive detail primarily from texture, lighting, proportion, and object placement. Geometry should describe shape; textures should describe surface; lighting should establish depth and mood.
- Favor muted, locally coherent colors: concrete gray, faded paint, dull brick, aged wood, earthy greens, off-white, warm fluorescent tones, asphalt, and charcoal. Preserve enough hue and value separation for materials and gameplay cues to remain legible.
- Design intentional compositions from the actual player camera: foreground framing, a readable midground, and a background with enough depth or silhouette to suggest a larger place. Use negative space and repetition deliberately.
- Avoid flat-shaded pastel dioramas, exaggerated polygon facets, voxel aesthetics, glossy modern PBR, neon synthwave, exaggerated VHS overlays, and generic all-black horror lighting unless explicitly requested.

## 3. Model construction

Build each asset around its silhouette, real-world purpose, expected viewing distance, and gameplay function.

- Start with simple boxes, planes, low-sided cylinders, and extruded profiles. Add geometry only where it changes a visible silhouette, creates meaningful depth, supports animation, or provides interaction.
- Use real or plausible dimensions for doors, stairs, vehicles, shelves, windows, furniture, railings, and buildings. Anchor sizes to the player and existing project units. Deliberately impossible scale is valid for surreal environments; accidental inconsistencies are not.
- Model meaningful architectural recesses and protrusions: window frames, entry alcoves, porch posts, balcony slabs, roof overhangs, steps, door jambs, and thresholds. Avoid completely flat textured facades when the camera can approach them.
- Represent small details such as brick mortar, bolts, labels, panel seams, and fine wood grain in textures rather than individual meshes. Use simple geometry or alpha-cutout cards for thin railings and distant complex details as appropriate.
- Use few segments on curved objects and retain a recognizable silhouette. Flat or hard normals suit planar architecture; selective smoothing suits curved forms. Do not make every object visibly triangulated.
- Build props with meaningful variation in shape and color instead of indiscriminately adding random noise or damage. A clean, functioning object can still look retro.
- Keep modular pivots, origins, scale, UVs, and transforms consistent. Use simple collision primitives or compound colliders when possible. Keep visual complexity separate from collision complexity.
- Do not impose arbitrary global polygon limits. As initial budgets for new assets only, simple props may use roughly 12–150 triangles, ordinary furniture and larger props 100–600, and prominent vehicles or complex pieces 300–1,500. Exceptions are justified by silhouette, camera distance, or gameplay. Profile before further optimization.

## 4. Textures and materials

Aim for reduced-resolution photographic surfaces, not merely solid-colored polygons or giant decorative pixels.

- Use legally available, project-owned, or procedurally generated surface imagery with recognizable material structure: brick, dirty or clean plaster, painted metal, wood grain, gravel, asphalt, carpet, tile, fabric, foliage, paper, and product packaging.
- Prefer diffuse/albedo textures with controlled color and subtle local wear where appropriate. Avoid heavy baked directional shadows that contradict scene lighting. Use subtle baked shading or vertex colors to improve grounding if compatible with the pipeline.
- Start around 32–128 px for small props, 64–256 px for ordinary props and materials, and 128–512 px for large repeating or important surfaces. These are starting texture dimensions, not mandatory limits. Use consistent apparent texel density rather than assigning a unique high-resolution texture to every object.
- Use tiling UVs for long walls, floors, roads, ceilings, and roof surfaces. Preserve believable brick, tile, and board sizes across modules. Do not stretch a single texture across an entire building if it destroys material scale.
- Prefer reusable trim sheets, material atlases, and shared palettes when they reduce repetitive work. Add decals or texture variants sparingly to break obvious repetition.
- Use nearest or point filtering for close, crisp retro texels when appropriate. Preserve mipmaps and distance filtering where needed to prevent distracting shimmer. Adjust per material and engine rather than forcing one global setting.
- Keep materials mostly matte, with simple lighting response. Use modest specularity for glass, metal, water, or wet pavement when meaningful. Avoid unnecessary 4K maps, intricate PBR stacks, and strong normal/parallax effects.
- Use simple cutout textures for vegetation and suitable thin details. Check transparent edges, alpha coverage, depth sorting, and distant readability. Do not place flat opaque rectangles where a cutout is expected.
- Never substitute uniform screen noise for actual surface detail. Texture grain belongs to the material; screen grain is a separate optional rendering treatment.

## 5. Vegetation and Organic Geometry

Target grounded retro realism, not stylized low-poly
or voxel vegetation.

- Simplify geometric complexity without simplifying
  the natural silhouette of organic objects.

- Use photographic or photograph-like foliage textures
  with alpha cutouts to represent leaves, needles,
  branches, grass, and small plants.

- Never represent foliage using large opaque green
  polygons, solid geometric crowns, flat discs,
  or generic stacked cones.

- Construct foliage from intersecting and overlapping
  textured cards with varied sizes, angles, orientations,
  and vertical distribution.

- Ensure foliage cards remain convincing from normal
  gameplay viewing angles, including from above and below.

- Use tapered trunks with subtle irregularities,
  plausible branch attachments, and correctly scaled
  bark textures.

- Do not use wood plank textures as tree bark.

- Preserve natural asymmetry, irregular silhouettes,
  gaps, overlapping branches, and variations in density.

- Create a small reusable set of tree variants instead
  of repeating one identical model across the map.

- Distribute vegetation according to natural growth
  patterns rather than uniform spacing and rotation.

- Use alpha clipping, double-sided rendering, and
  distance filtering where appropriate.

- Prefer existing suitable textures and reusable
  foliage atlases over complex procedural geometry.

- If suitable foliage textures are unavailable,
  do not silently substitute opaque polygonal leaves.

- Validate vegetation at close, medium, and long
  distances using the actual gameplay camera.

- Inspect the result without fog or post-processing.
  Reject assets that only look acceptable when obscured
  by atmospheric effects.

## 6. Visual Fidelity over Geometric Simplicity

Low poly is a technical constraint, not a visual style
by itself.

Simplify the mesh, not the identity of the object.

Preserve realistic proportions, material characteristics,
natural silhouettes, and recognizable structural details.

Use textures to recover visual complexity lost through
geometry simplification.

Reject assets that resemble placeholders, Minecraft,
stylized low-poly asset packs, or primitive geometry
with generic textures applied to them.

Never trade visual coherence for faster implementation.

## 7. Map construction and environmental composition

Design a believable, playable place before decorating it. A map is more than a collection of props.

1. Establish the space's purpose and gameplay route. Identify entrances, exits, landmarks, sightlines, boundaries, and usable areas. Define the spatial rule if the map is surreal.
2. Block out the entire relevant route using the player camera and movement scale. Confirm proportions, collision, vertical clearance, transitions, and navigation before detailed modeling.
3. Create a small kit for recurring architecture: wall segments, corners, doors, window units, floors, ceilings, stairs, roofs, pillars, railings, and trims as needed. Use a consistent snap grid and module heights, aligned pivots, and shared UV scales.
4. Build the primary silhouette and large masses. Use setbacks, repeated openings, different floor elevations, corridors, stairways, and clear landmarks to give the place structure.
5. Add material families and contextual props in layers. Start with objects that explain the function of the place, then add secondary objects and small accents only where useful.
6. Establish the atmosphere with lighting, background, and sound when in scope. Inspect the result along the entire gameplay route, not only from an attractive editor angle.

- Give spaces believable infrastructure: doors connect somewhere, balconies belong to rooms, parking lines fit vehicles, aisles support movement, and structural elements have plausible support. Non-Euclidean layouts may intentionally break these rules while retaining local coherence.
- Use occlusion, corners, courtyards, trees, hills, walls, and atmosphere to manage visibility and imply spaces beyond the playable area. Do not simply leave the edge of the world exposed.
- Use repeated modules to establish architectural rhythm; vary entrances, window states, foliage clusters, materials, and object placement where useful. Do not randomly rotate or scale structural elements to disguise repetition.
- Keep ordinary negative space. Do not fill every surface or room with clutter. Conversely, do not confuse a bare blockout with an intentionally sparse finished environment: meaningful materials, edges, scale cues, and lighting must still be present.
- Place focal objects and landmarks according to the route. Avoid procedural scattering that blocks movement or hides interactions.
- For large or surreal structures, use human-scale doors, stairs, handrails, or props to communicate scale. Repeated monumental forms, long sightlines, and negative space can establish awe without horror decoration.

## 8. Lighting, atmosphere, and weather

Select the mood according to the scene's purpose. Preserve the same modeling and texturing language across different moods.

- Use ambient light and a coherent main environmental light first, then add practical lights at believable sources: ceiling fixtures, porch lights, windows, streetlights, or signage. Avoid indiscriminate fill lights and arbitrary colored rim lighting.
- Prefer soft overcast light, broad ambient shading, simple directional light, restrained lightmaps or vertex lighting, and readable contact shadows where supported. Direct daylight is valid; not every scene must be gloomy.
- Keep dark areas readable enough for the intended gameplay. Let local brightness and material contrast create depth. Do not lower exposure across the entire map merely to make it atmospheric.
- Use distance fog when it supports depth, weather, mood, or world boundaries. Match the fog to the sky and ambient light. Keep nearby geometry and important interactions clear. Use smooth distance falloff, not an obvious opaque wall at a fixed distance.
- Vary atmosphere by setting: daylight haze, damp gray rain, clean indoor air, warm artificial lighting, wooded shade, evening light, or clear sun. Choose one coherent atmospheric treatment rather than enabling every effect.
- Rain, wind, drifting particles, or wet surfaces are optional. Use lightweight systems, coherent direction and scale, and appropriate sound where available. Weather is not a substitute for scene design.
- If audio is within scope, support the environment with understated contextual ambience: wind, insects, distant traffic, room tone, fluorescent hum, or ventilation. Silence can be intentional. Do not add stingers, unsettling drones, or jumpscares unless requested.

## 9. Retro rendering

Apply a consistent retro presentation at the rendering layer. Keep it configurable and distinct from asset authoring.

- Reuse the existing retro render pipeline or shared effect settings. Do not create a separate renderer for every map or migrate the project to another pipeline for aesthetics alone.
- If no suitable presentation exists and the task includes rendering, test a low internal 3D resolution such as 320x180, 426x240, or 640x360 for a 16:9 viewport, then upscale with nearest filtering. Select the result from gameplay captures. Preserve aspect ratio and render text/HUD separately at a readable resolution where possible.
- Consider restrained color quantization, subtle dithering, light image grain, or limited texture precision. Evaluate each independently; use only the effects that contribute to the target.
- PS1-style vertex snapping, affine texture warping, and VHS artifacts are optional stylistic features, not required for a Puppet Combo-inspired appearance. Leave them disabled by default if they have not been established by the project. Avoid strong camera jitter, full-screen blur, heavy chromatic aberration, scanlines, or temporal noise that overwhelms the scene.
- Avoid modern cinematic bloom, excessive depth of field, glossy screen-space effects, or high-contrast grading that fights the low-fidelity aesthetic. Do not disable existing gameplay-critical rendering features just for authenticity.
- Verify stability during player movement: thin lines, foliage, distant geometry, pixelated edges, and interaction prompts must remain sufficiently legible. Expose meaningful settings through existing configuration mechanisms when applicable.

## 10. Production speed and asset reuse

Choose the fastest method that reaches the intended look without sacrificing gameplay or making future maps harder to build.

- Prefer existing asset > reusable variation > simple new model > bespoke complex model, provided the result fits the scene.
- Work in complete vertical slices: blockout, materials, lighting, contextual props, collision, and a playable check for one representative area. Reuse the validated approach for the rest of the map.
- Build reusable families rather than one-off assets: a wall kit, window kit, door kit, vegetation set, prop pack, and shared material family only as needed by current or clearly repeated work. Avoid building an elaborate asset framework for a single object.
- Use deterministic procedural placement or generation where it saves genuine effort: window repetitions, shelves, parking lines, fences, foliage clusters, and repetitive building modules. Keep layout parameters inspectable and allow manual exceptions. Do not proceduralize a small handcrafted task unnecessarily.
- Use simple procedural geometry, existing engine primitives, mesh generation, or available modeling tools as appropriate. Prefer editable source assets or clearly regenerable meshes; do not depend on unavailable plugins or external generators without approval.
- For many instances, use shared meshes/materials, instancing or batching where supported, and simple colliders. Consider culling, visibility, LODs, light costs, and transparency overdraw according to measured needs. Low poly does not automatically mean low rendering cost.
- Never overwrite unrelated assets or global settings casually. Inspect current changes, avoid editing files owned by parallel work, and isolate new scene-specific assets when practical. Integrate shared changes narrowly.
- Stop adding detail when the model reads correctly from the player camera and further refinement does not improve gameplay, silhouette, material identity, or mood. Avoid unnecessary custom shaders, dependencies, high-resolution textures, and decorative systems.

## 11. Validate before finishing

Use the engine's available scene preview, game view, test run, screenshot, or inspection tools. Verify at the actual player camera and target render settings when possible.

- Does the scene read as a specific place even without fog, grain, or other post-processing?
- Are silhouettes, architectural details, materials, and object sizes convincing at normal play distance?
- Is the intended mood achieved without introducing unrequested horror, clutter, decay, or darkness?
- Are repeated materials coherent in texel density, UV scale, and visual treatment?
- Is the route playable, with correct collisions, clearance, interactions, and transitions? Are there visible gaps, z-fighting, missing textures, or exposed world edges?
- Is the rendering stable in motion? Are lighting, fog, pixelation, and foliage readable?
- Could later maps reuse the assets without duplicating meshes, materials, or level logic? Have unrelated systems and existing work been preserved?

Fix concrete problems within scope. If previewing, testing, or profiling is unavailable, state exactly what was not verified. Do not invent screenshot reviews, performance measurements, or visual approval.

## 12. Completion

When implementing, provide a short summary of the environment or assets actually created, reusable pieces added, important visual decisions, validation performed, and any remaining limitations. Do not turn the final response into an exhaustive list of files or generic art theory. When asked only for design or review, give actionable changes tied to the specific scene and prioritize the highest-impact improvements.
