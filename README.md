![Game Dev Portfolio - audio, UI, environment art and video](gamedev-banner.svg)

# Game Dev Portfolio

A portfolio of my indie game development work (2024-2026), built together with a
partner in a two-person team. Across several projects I handled the **audio**, **UI and
graphics**, **environment art**, and **video editing**.

What follows is a selection of examples from a number of different projects - a
representative sample, not a complete showcase. Each section shows only a few pieces of a
much larger body of work, chosen to show the range of what I did and the tools I used.

I'm now focused on cybersecurity (see my [security projects](https://github.com/1Juke)),
but this work shows the self-directed, multidisciplinary side of my background, and
how quickly I pick up professional tools.

Each section below has a short explanation of what I did, with screenshots where I have them.

---

## Audio & sound design
*FMOD, Reaper*

I composed the music and built the interactive game audio for our projects. The music
is written and mixed in Reaper and implemented in FMOD as event-based, parameter-driven
audio that reacts to what happens in the game.

**Interactive music (FMOD).** For a fast-paced, Halloween-themed arcade game, I built the
soundtrack as an adaptive event: a game-state parameter and transition logic move the music
between an idle state and active play instead of using a single looping track.

![Interactive music event in FMOD](audio/fmod-interactive-music.png)

**Layered sound design (FMOD).** For a tree-cutting simulator, I designed the key impact
sounds from several layers stacked and timed together - an axe hit, for example, built from
metal, fiber-crack, debris and whoosh layers - driven by a game parameter and placed in 3D
with a spatializer and reverb. The project also uses looping and procedural ambience (wind,
birds, insects) and a full event hierarchy for music, ambience, SFX, rewards and UI.

![Layered impact sound in FMOD](audio/fmod-layered-sfx.png)

**Composition & mixing (Reaper).** I write and mix the music myself, combining a professional
orchestral library (BBC Symphony Orchestra) with synths (Vital) across many tracks, with
automation and mix sends for reverb and delay.

![Reaper composition session](audio/reaper-session.png)

These are a few examples from a larger set of audio work across the projects.

---

## UI & graphics
*Photoshop*

I designed the user interface and visual identity for our projects in Photoshop - screen layouts,
interface components, title lettering, logos, key art and parallax backgrounds - keeping one
consistent look across everything.

**Game screens & UI components.** For a fast-paced, Halloween-themed arcade game, I designed the
screens and interface as one cohesive system: custom beveled buttons (retry, menu), the
"slime"-style title lettering, score panels, and a shared color system.

![Game UI screens designed in Photoshop](ui/ui-screens.png)

**Logo, mascot & key art.** I designed the game's mascot and emblem - a clean, reusable logo mark -
and used it in promo-style key art for the game's branding.

![Game logo and mascot mark](ui/ui-logo.png)

![Key art built around the mascot](ui/ui-keyart.png)

**Parallax backgrounds.** I built the game's backgrounds as layered parallax comps (clouds, far
mountains, mid mountains, fog, near hills, ground) so they scroll with depth in the engine.

![Parallax background built in layered Photoshop comps](ui/ui-background.png)

I work non-destructively: organized layer groups, embedded Smart Objects for reusable pieces, and a
named color system (grouped swatches) so the whole look stays consistent.

These are a few examples from a larger set of UI and graphics work across the projects.

---

## Environments
*World Creator (BiteTheBytes)*

I built terrain and natural environments in World Creator, a dedicated procedural terrain tool.
Each scene is a full biome: shape and heightmap layers, erosion and sediment simulation, surface
materials, and scattered vegetation, rocks and detail - composed into a believable landscape.

**A range of biomes.** I've built several distinct environment types, from a lush temperate forest
with a flowing river to coastal cliffs and an arid palm beach - each with its own terrain shape,
material palette and vegetation.

![Forest river environment in World Creator](environments/env-forest.png)

![Coastal cliffs environment in World Creator](environments/env-coastal.png)

![Arid beach environment in World Creator](environments/env-arid.png)

**Technical depth.** The terrains use a layered biome setup - shape, mask and paint layers with
object distribution - on high-resolution heightmaps, with a stack of
filters and simulations (hydraulic erosion, sediment, shore and scatter effects) to get
natural-looking slopes, riverbanks and coastlines.

These are a few examples from a larger set of environment work.

---

## Unity
*game engine*

I'm comfortable working in Unity - it's where the audio, art and environments above come together
into a playable scene. I import terrains, models, vegetation and audio, set up scenes, lighting and
a first-person controller, block out levels with colliders, and connect FMOD audio events in the
engine.

![Forest scene assembled in Unity](unity/unity-forest.png)

![Level blockout in Unity](unity/unity-blockout.png)

---

## Video editing
*Premiere Pro, After Effects*

I also handled the video editing for our projects (trailers and promo videos), and I'm comfortable
working in Adobe tools - Premiere Pro and After Effects.

---

## The projects

Most of this work comes from a two-person indie team making small games over a few years. One of
them was a complete, released project: a first-person horror game we published on itch.io and later
chose to take down. I worked on its audio, UI and atmosphere.

![First-person horror game - candlelit room](games/horror-candles.png)

![First-person horror game - environment detail](games/horror-room.png)
