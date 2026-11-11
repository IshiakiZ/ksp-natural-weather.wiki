# Natural Weather: the long description

The front page is kept short. This is the mod in full: what it does, its settings, what is good to know, and what was
tried on each system. It was the front page until 2026-10-12, when that was cut down; it was brought up to 0.5.0 on
2026-10-20.

Weather that is seen and felt. The wind that rocks a plane is the wind that bends the smoke beside it and
slants the rain past it; clouds dim the sun; storms flash and rumble; and the launch pad has a go / no go
with a forecast, as real launches do.

For Kerbal Space Program 1.12.x. Needs [Keystone](https://github.com/IshiakiZ/ksp-keystone) 0.9 or later, a separate download ([its
page on SpaceDock](https://spacedock.info/mod/4665/Keystone)): this mod does not load without it. Better with
[Natural Light](https://github.com/IshiakiZ/ksp-natural-light) 0.10 or later (cloud light, and the rain, snow, fog and dust veiling
the distance), [Volumetric Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions) (smoke in the wind; dust devils from
its 0.8.0) and the Harmony mod (wind on craft); without each, that one part does nothing.

## What it does

* **Wind on craft**, through the game's own aerodynamics: drag, wings, control surfaces and parachutes all
  feel it, with gusts as the flight simulators model them (stronger near the ground, rougher by day, under
  cumulus and near storms) and the wind turning and strengthening with height to a jet stream. Downbursts and a
  storm's own air are felt too.
* **One weather for every world with air**, the same for everyone at a given place and moment: worked out
  from the place and the clock, so a quickload brings back the same sky and the weather can be forecast.
  Kerbin's is mostly fair (as installed) with weather systems, afternoon showers and storms, dawn fog and
  snow where it is cold; Duna has dust storms; Eve a deck of cloud that never goes away; Jool bands of wind.
  A planet pack can give its worlds climates of their own (since 0.5.0: [How it works](How-it-works)).
* **Cloud where real cloud forms** (0.5.0). The usual sky is cloudy, in the kinds and at the heights weather observers
  record on Earth: over the sea the trade winds' heaps a kilometre or two deep under their lid, decks of stratocumulus
  (thickest before dawn), low grey stratus over cool seas; over land heaps by day, their tops spreading into pads by
  evening; altocumulus in patches and cirrus above. Seen from afar it lies as Earth's does from space: the storms of the
  middle latitudes as commas, with a broad shield ahead, a front trailing behind and a clear slot between; the equator's
  storms in clusters along a wandering line; decks only in some regions, closed cells by the coast thinning to open
  cells and heaps out to sea; heaps gathered into clumps and fields with clear sky between; fog in patches.
* **Clouds of its own**, drawn as volumes the light goes into: heaps built of lumps upon lumps that come, grow and
  fade, gathered into banks; storms with anvils; stratocumulus in pillows and cells; altocumulus as soft, frayed
  cloudlets in loose rows, the thinnest in wisps with holes; sheets; cirrus. Lit through by the sun, shaded inside by
  how much cloud lies towards it, fading into the distance in the same air as the land (Scatterer's, where it is
  installed). From orbit: fields of heaps in clumps of several sizes, an overcast whole, decks in their cells,
  hurricanes with their eye, arms of ice combed out along their bands and lumpy lines of storms under them. A craft
  leaves its path through cloud. Their shadows lie on the ground, the sea and craft in each heap's own shape, lit by
  the sky (blue-grey, not the sunlit colour darkened). [Clouds](Clouds) says how.
* **Cloud light**: under cloud the sun is dimmed and the sky's light greys and spreads: about a fifth of a
  clear day's light under an overcast and a twelfth in rain, as on real days, and the camera's eye opens for
  it (with Natural Light).
* **What falls**, round the camera, streaked by the wind and by the craft's speed: rain as faint silvery streaks,
  white flakes, freezing rain, ice pellets and hail (large hail breaks panels left out: a setting); beyond them the
  distance greys out in rain and whitens in snow (with Natural Light). A rainbow where the sun is behind the camera
  and rain in front of it.
* **Drops on the camera** (a setting), each simulated: they land where the camera faces the rain, run together, are
  swept by its movement and by the air past the glass (since 0.5.0: in the lee of the camera's own body, with the wind
  behind it, they stay put), run down and dry. Under water the glass holds none, and coming out it is left a sheet of
  water that breaks into drops, more or fewer by how fast it came out (since 0.5.0); in orbit none land.
* **Wet ground** where rain has fallen: darker and shining, water standing on level ground until it dries. (Until 0.5.2
  the standing water was laid over everything see-through in front of wet ground, fire, smoke and flame among them: rows of
  small flat mirrors through a fire burning on a wet pad. Now it is laid with the ground, and what stands in front of it is
  drawn over it.)
* **Lying snow** (0.5.0, a setting): where snow has fallen in the last three days and it has stayed cold enough, the
  ground is white until it thaws: in patches while it is thin, from a line on the hills and deeper higher up, blue in
  shade, lamp-lit by night; not on the sea or on craft. In a wind its fine snow **drifts** along the ground in streamers,
  a low white veil streaming over the field.
* **Lightning and thunder**: storms flash; a flash to the ground is drawn and lights the scene; its thunder
  is made from the channel's own shape and arrives as late as the distance makes it. A craft in a storm, or
  climbing through cold cloud near one, can be struck.
* **Violent weather**: downbursts; tornadoes and waterspouts; hurricanes with their eye, wall and bands; squall lines.
* **Dust devils** (0.5.0): whirlwinds of dust on hot, still afternoons over dry ground, on Duna and in Kerbin's deserts,
  drawn by Volumetric Explosions 0.8.0 or later.
* **Fog, haze and dust**: fog by kind (ground, sea, hill, steam, under rain), each as deep as it lies; how far one can
  see falls in fog, heavy rain and dust storms, and the distance is veiled by as much (with Natural Light): a dust
  storm on Duna is an ochre murk. Fog seen from well above is drawn by the clouds (since 0.5.0), banks lying on the sea.
* **Haloes**: the ring round the sun in a veil of ice; since 0.5.0 the tangent arcs above and below it (spread into
  wings with the sun low, drawn round the ring as the circumscribed halo with it high), the sun pillar under a low
  sun, and the moon's ring by night, the brightest moon lighting a veil of ice.
* **Icing** (a setting): in cloud colder than freezing, in freezing rain and freezing fog, ice builds on a craft,
  which is heavier, drags more and lifts less; speed, engines and warmer air melt it off.
* **Its sounds**, made by the mod: rain, hail, thunder, the wind near the ground; since 0.5.0 the air rushing past a
  craft in flight, as loud as it presses on it, and rain and hail drumming on the cockpit, duller through its walls,
  the rain louder the faster a craft goes through it.
* **Launch weather**: go / no go for the pad, by rules adapted from NASA's (wind at the pad, shear aloft,
  lightning within 18.5 km in the last half hour, anvils, precipitation, thick or towering cold cloud), and
  a three-hour forecast.
* **A real city's weather**, if you like: type a city and Kerbin's weather round the space centre becomes
  that city's, from online, kept across sessions.
* **For other mods**, through Keystone's `Weather`: our own clouds draw from it, Natural Light lights by it,
  Natural Ocean's sea goes by its wind and shows its clouds' shadows, the AI Bridge flies by it.

## Install

Install [Keystone](https://github.com/IshiakiZ/ksp-keystone) 0.9 or later first: it is a download of its own, and its `Keystone`
folder goes into your KSP `GameData`. Then copy the `NaturalWeather` folder from this mod's download into `GameData`
beside it.

## Settings

In the Keystone window (the keystone button on the game's toolbar, or Option-K on a Mac, Alt-K elsewhere):
the weather (as it comes, or one kind held), how often it turns bad, how fast it changes, the wind and the
gusts, which worlds have weather, whether wind moves craft (off: look only), whether it can tip landed
craft, whether lightning can strike, whether large hail breaks panels, ice on craft, and each thing drawn (cloud light,
smoke in the wind, what falls, drops on the camera, wet ground, lying snow, lightning, fog, dust, dust devils) with the
sounds' loudness; then the clouds' own (how finely, how much, how thick, how bright, a craft's wake through them, their
shadows, heaps built of lumps, hiding EVE's clouds). The page also shows the weather now and the launch go / no go with
its forecast. Keystone's "Set for speed" puts the clouds' detail at "lower". Each one is in [Settings](Settings).

**A city's weather goes online.** A city typed on the page is sent to Open-Meteo (open-meteo.com) to find it
and to fetch its weather, every quarter of an hour while the game runs; nothing else is sent. An empty box
sends nothing. Weather data by Open-Meteo.com (CC BY 4.0).

## Good to know

* **The newest kinds are first versions:** a tornado's funnel is smooth, a storm's tower can look like a ball from
  afar, fog has no banks with edges, wet ground ends 400 m out. [Limits](Limits) and [Clouds](Clouds) say what is
  wrong with each.
* **Lying snow is not seen from orbit** (the planet there is the game's own far picture of it). Its shader for Windows
  is built on the Windows PC; until it is, Windows logs "lying snow: not drawn" and shows none (the drifting snow is the
  game's own particles, and shows there too).
* **The clouds cost frames**: a few milliseconds a frame on the Mac they were made on, more under a sky full of cloud.
  "Cloud detail" at "lower" draws them as far and as tall, more coarsely. What each part costs is in [Clouds](Clouds)
  and [How it works](How-it-works).
* **EVE and Scatterer**: where these clouds are drawn, EVE's cloud layer, its puffs and its cloud shadows are hidden
  (told not to draw, never destroyed; a setting), from the first frame on a world and for as long as these are drawn;
  EVE's city lights stay. Scatterer's sun flare goes behind these clouds (on OpenGL not behind a cloud within the near
  camera's 400 m).
* **Blackrack's volumetric clouds**: hidden where these are drawn, with his rain, his sounds and his wet ground. With
  these clouds switched off his are drawn instead, and the weather near you goes by his: rain under his rain, ice in his
  clouds, lightning strikes in his storms, the light dimmed under them. The mod's own rain and wet ground are drawn in
  place of his; his lightning and his drops on a cockpit's windows stay his.
* Its clouds are drawn over worlds with ground under their air. Jool has none, and keeps the clouds the game
  (and EVE) draw it with: its weather is wind, rough air and lightning within the cloud.
* Wind moves craft only with the Harmony mod (HarmonyKSP) installed. Where another mod already puts wind
  into the game's aerodynamics (the Kerbal Weather Project, Advanced Atmosphere Tools), that one wins.

## Where it works

| System | |
| --- | --- |
| Mac | Made and tried here (KSP 1.12.5, OpenGL). Everything 0.5.0 adds was looked at here only. |
| Windows | **0.5.0 tried** (2026-10-20 and 21, with Scatterer and EVE: fair, cloudy and stormy skies, the shadows, lying snow, the drops on the glass, towering heaps, a thin layer from inside it); the lumpier heaps with less grain in fair, cloudy and stormy skies, held still and in motion (2026-10-24); beside Deferred 1.3.5 on Direct3D, and beside FAR and KSP Community Fixes. 0.6.0's weather centre, Doppler and sonic booms: the Mac only so far. **Before that:** on 2026-10-18 the Windows PC ran the mods as they stood that morning (0.4.0 and the first of 0.5.0's changes: the middle sky's pads in rafts and cells, fog seen from over it, the haloes' arcs and pillar, drops under water), its Direct3D shaders built from them: on Direct3D 11 and on OpenGL every mod loaded with no exception or error, and fair, cloudy and stormy skies over the pad, a launch and a crash looked alike on both. There the clouds' program is kept unoptimised on purpose: the cloudy sky over the pad took 9.0 ms a frame so, 13.6 ms optimised (12 on OpenGL). What came after (the twitch mended, the usual sky and the new cover, the clouds from afar and from above, the shadows' tint and shape, the hurricanes' arms and bands, lying and drifting snow, the sounds on a craft, EVE's puffs and Scatterer's flare) was not run there until 2026-10-20 (above), its Direct3D shaders built on the PC. Before that: tried on Windows 11 (KSP 1.12.5, Direct3D 11, with HarmonyKSP) on 2026-10-10, in a development build that held one kind of weather at a time at the launch pad: cloudy, rain, fog, snow and a storm, the clouds drawn by their shaders built for Direct3D, rain's streaks, and the distance veiled by Natural Light as far as the weather said one could see (1.8 km in rain, 150 m in fog, 900 m in snow). With the game started on OpenGL (`-force-glcore`) the clouds drew nothing until the OpenGL bundles were packed again on 2026-10-10 (see [Clouds](Clouds)); since then they draw. Later that day: its sounds, recorded where the game's sound leaves it (rain's hiss, the thunder of a flash 1.5 km off arriving 4.5 s after it, the wind's roar in a dust storm; silence in clear weather), lightning at night (its channel was hidden by the clouds wherever there was cloud behind it; now drawn after them, from the ground to the cloud base, on Direct3D and OpenGL), a real city's weather (Reykjavik typed on the page: the space centre's weather became its overcast, 5 °C and southerly wind), the wind carrying a capsule under its parachute (as fast as the wind, within 0.2 m/s; straight down with the push off), and Duna's dust storm. Then 0.3.0's remade clouds (2026-10-11, their shaders built for Direct3D again that day, with HarmonyKSP and TUFX): fair weather, a mostly cloudy sky and a storm held in turn, each photographed from the ground at the pad, from 2,500 m among the clouds and from 6 km above them: small white heaps with flat bases on a blue sky; larger heaps under grey sheets, with storms standing as flat-topped towers; an overcast with dark towers; picture for picture as on OpenGL on the same computer. With TUFX taken out (the game drawing straight to the screen) the clouds were seen again over the pad and the sea, behind a launch's smoke and a crash's. Rain's streaks against the sky, and a flash of lightning seen by chance over the sea. Two faults of Direct3D, where one camera draws the whole scene, were found and mended that day: the clouds were laid over smoke, flames and spray however near (a rocket's smoke column stood behind the clouds of the horizon), and over Natural Ocean's nearest waves and, with the camera under water, the underside of its surface (see [Clouds](Clouds)). Still so there: with the camera among the clouds or above them, and wherever Scatterer is installed (not tried), far clouds are drawn over near smoke; and from below, a trail that has climbed above the clouds shows in front of them. EVE's puffs are drawn on Direct3D 11 from a command buffer, which the mod's old search by shader name never found; since 0.5.0 they are found by their holder's name on any system, which has not been seen on Windows yet. |
| Linux | **Never run.** With NVIDIA's driver the clouds would have drawn nothing before 2026-10-10, as on Windows on OpenGL. |

More: [how it works](How-it-works), [clouds](Clouds), [kinds of cloud](Kinds-of-cloud), [research](Research),
[design](Design).
