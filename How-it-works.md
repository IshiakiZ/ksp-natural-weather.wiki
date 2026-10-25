# How it works

Natural Weather's own code is in `src/NaturalWeather`. What it found out before it was built is in
[Research](Research), and what it set out to be in [Design](Design); this page is what it is.

## The weather itself

Everything is worked out from the place and the game's clock alone (`Model.cs`). Nothing is stepped forward
from one moment to the next and nothing is saved, so:

* the weather at a place and moment is the same for every mod that asks, and after a quickload;
* time warp skips ahead for free;
* the weather of the coming hours can be worked out now: that is the forecast.

A world's weather is a few smooth fields over the whole planet, each a sum of large and small waves of noise
("a weather map", as Horizon's clouds are drawn from, but made instead of painted):

* **Moisture** says where the weather systems are. Its pattern drifts with the winds aloft (westward in the
  trade-wind belt near the equator, eastward in the middle latitudes) and changes into a new one over about
  three hours of game time. Where it is high there is a sheet of cloud and rain; where it is low the sky is
  clear; at the edges of wet areas, where it changes, showers line up as along a front. It is wetter near the
  equator and in the storm tracks, drier in the subtropics and at the poles, and the setting **Bad weather**
  moves it all wetter or drier (0.25, as installed, is mostly fair). Since 0.5.0 this pattern is much weaker where the
  storms of the middle latitudes are (below): theirs are the systems there.
* **The sun's warming** follows the sun at each place, lagging it: air rises most in the middle of the
  afternoon, more over land than over the sea. With enough moisture it heaps fair-weather cumulus through
  the day and, wetter still, showers and thunderstorms.
* **Storms and showers** are cells on two lattices of places about 22 km apart, each with a chance of a cell
  every cycle of a hundred minutes, the two lattices half a cycle apart. A cell is born, grows for a quarter
  of an hour, rains for half an hour and dies; it is as strong as the warming and the moisture where it is
  allow; the strongest are thunderstorms. They drift with the weather.
* **The storms of the middle latitudes** (since 0.5.0, `Lows.cs`), as NASA's EPIC camera shows Earth's from space: a comma
  of cloud curled round each low's centre, a broad shield of it ahead (the warm front), a long narrow band trailing back
  towards the equator and the west (the cold front), a clear wedge between the band and the head (the dry slot), low cloud
  in the warm sector, and showers in cells in the cold air behind. Each is born at 36 to 50 degrees, carried east by the
  westerlies and a little towards the pole, and lives about fourteen hours (by the weather's pace), growing, mature,
  winding in and filling; several along each storm track at once. Its size goes by how fast the world turns, as real ones'
  does (by how far air spreads before the turning bends it): about a quarter of the Earth's on Kerbin, which turns four times
  as fast, a head some 150 to 210 km across and a front three times as long. The wind blows round their lows. The equator's
  storms come in clusters along a wandering line.
* **The usual sky** (since 0.5.0, `Model.Usual`, `Dapple`): what the sky holds where no system is over it, set against
  what weather observers record of Earth ([Kinds of cloud](Kinds-of-cloud), "How much of each"). The lowest air's
  stability decides the low cloud (`Base.Stab`: the sinking air of the subtropical highs and cold air cap it with a lid,
  the equator's rain belt rises): over the sea the trade winds' heaps a kilometre or two deep under their lid, heaps under
  a breaking sheet, decks of stratocumulus (thickest before dawn), low grey stratus over cool seas; over land heaps by
  day, their tops spreading into pads by evening, a sheet at night where the air is damp, clear deserts under a strong
  lid; altocumulus in patches; more cirrus over land and the rain belt. Storms are 3 to 17 km in radius (2.5 to 8
  before). Held weathers keep their names: clear has none of it, fair heaps and little altocumulus, cloudy a deck,
  overcast a low sheet.
* **Where it gathers** (since 0.5.0): seen from afar Earth's cloud lies in systems, decks and clumps with clear sea between,
  not spread evenly, and so does this. The lowest air's lid comes in regions of a few hundred kilometres, scaled to the
  world as the storms are (a pattern of Earth's 700 km would be nearly all of Kerbin, and every deck, desert and field of
  heaps would change along a line of latitude); decks lie only in some regions of the stable band, off the west coasts of
  the land in the subtropics, thinning from closed cells by the coast to open cells and heaps out to sea and at their
  edges; a broken sky's heaps gather into clumps of about 45 km and fields of about 180 km with clear sky between, a region
  keeping nearly its cover; radiation fog lies in patches. (The development build's `Probe.Cover("old")` puts back the
  cover as it was before 2026-10-19, the usual sky without the storms and the gathering, to compare.)
* **The game's own temperatures** (by latitude and height, read from the game's curves when a world is first
  seen) decide rain or snow, the height of freezing (for the launch rules and for lightning set off by
  rockets), and **dawn, damp and calm** together make fog.

Each world has its own climate (`World.cs`): Kerbin's as above; Laythe wetter and more maritime; Duna dry, its
weather dust storms (local ones often, now and then for weeks one over the whole world) with strong winds;
Eve under a deck of cloud that never goes away, its air slow at the ground and fast high up, its rain drying
before it lands; Jool in bands of wind of a hundred metres a second and more, rough throughout. A world from a
planet pack gets a climate worked out from its air and whether it has seas.

The land and the sea are read from the game's terrain once (a coarse map, made a few dozen points a frame
when a world is first wanted).

## The wind

At 10 m above the ground (`Model.Make`): the prevailing wind for the latitude (trade winds from the east near
the equator, westerlies further out, polar easterlies), the weather systems' own winds (round the wet lows, as
the world's turning makes them, and straight into them near the equator), a sea breeze on coasts by day and a
land breeze by night, and storms' outflow (the gust front that runs out ahead of a storm's rain). Near the
ground the air is mostly still (since 0.2.0): at night and through the morning the ground cools the air over it
into a layer the wind above slides over; by day the sun's stirring brings a little of the wind above down in fair
weather and most of it in unsettled weather, when a system's own wind blows (and all of it on a held "Windy" day).
Measured over eight days at the space centre's pad, every ten minutes, the weather as it comes, the mean wind 2 m
up was still (under 0.5 m/s) 53% of the time, light (to 2 m/s) 45%, a breeze (to 5) 1.4%, moderate (to 10) 1%, and
stronger only in a storm's gust front; by night still 72% of the time; 0.6 m/s on average (0.9 at 10 m). Asked for:
smoke near the ground drifts slowly, the wind "90% of the time zero, and then the rest minimal wind, and very, very,
very rarely strong wind". (Before 0.2.0 it was as windy as a real coast: still 3% of the time, a breeze or more 47%,
2.5 m/s on average 2 m up. The "Wind" setting still makes it as strong as anyone likes.)

With height (`Model.Mean`) it grows as a power of the height up to the top of the layer of air the ground
holds back (about a kilometre by day, a few hundred metres at night), turning as it goes, then towards the
wind high up: a jet stream about 10 km up on Kerbin (westerly in the middle latitudes, weaker and easterly over
the tropics, meandering over days), and now and then a thin layer where it turns and strengthens sharply
(what scrubs real launches for "upper-level wind shear").

**Gusts** (`Gusts.cs`) are the flight simulators' turbulence: von Kármán's spectrum, with the sizes and
strengths of MIL-F-8785C near the ground (the vertical gusts a tenth of the wind at 6 m, the eddies as big as
the height), rough inside and under heaped cloud, rougher still near storms, smooth in clear air aloft. They
are a field frozen into the air and carried along by the wind: twenty waves of every size from 4 m to 2 km
in each of three directions. Any point at any moment can be asked, so a craft, the smoke beside it and the
rain all feel the same gust; the pattern is renewed every minute and a half.

## The wind on craft

The game works out how fast the air goes past a part in three places, and in each takes the air to be still.
Three small changes, made with Harmony as the game runs (`Aero.cs`), take the wind away there:

* the drag sums (`FlightIntegrator.UpdateAerodynamics`): just before a part's airspeed is stored, which drag,
  body lift, parachutes and dynamic pressure are all worked out from;
* wings (`ModuleLiftingSurface.FixedUpdate`) and control surfaces (`ModuleControlSurface.FixedUpdate`): the
  frame's velocity, the moment it is fetched, less the wind.

The game's code is matched by the names of what it calls, and the log says how many places were changed in
each ("the drag sums changed in 1 place(s), wings in 1, control surfaces in 1").

The wind over a craft is worked out once a physics step: at its middle, and (for the craft being flown) six
more points a few metres off each way, so that each part gets the wind where it is and gusts that differ along
the craft turn it. Other craft about feel the wind once at their middle. **Wind moves craft** off makes the
weather look-only; **Wind can tip landed craft** off spares craft on the ground or the sea.

What does not change: the navball's surface speed (it is speed over the ground), orbits, and craft on rails.

## What is drawn, and how

* **Cloud light** (with Natural Light 0.10.0): the clouds over the craft, and along the line to the sun, take
  the sun's direct light (by how thick each layer is: thin cirrus little, a storm all of it); the sunlight
  they take is spread over the sky, which then lights everything more evenly and greyer (`Provider.ShadeAt`,
  `Keystone.Weather.Shade`). Each layer lets through 1 / (1 + 0.15 x its optical depth) of the light (the
  two-stream rule for cloud), so an overcast of stratus leaves about a quarter of a clear day's light on the
  ground, a raincloud a tenth, a thunderstorm's base a twentieth: the ranges measured on real days are a tenth
  to a quarter, a twentieth to a tenth, and less. Natural Light works the light out from a clear day's (its sun
  and its sky as they show on level ground) and opens the camera's eye for what the clouds take, as a camera's
  meter does. Heaped cloud with blue sky between greys the light much less than a sheet of the same cover.
  Where our own clouds are drawn, they dim the sun themselves and this leaves it alone.
* **Rain and snow** (`Rain.cs`): Unity's particles with the game's own particle shaders, round the camera:
  drops as thin streaks (3 to 5 cm wide, never more than three pixels in a picture 1080 high, in a box 24 m
  about the camera: beyond that a drop is too thin to see), smeared over a twentieth of a second as a film
  camera's shutter would, falling at real speeds (4.5 to 8.5 m/s), slanted by the same wind, streaked along the
  craft's own motion when the camera rides with it; more drops in the light of each lamp near the camera (how
  rain is seen at night), in that lamp's colour; a hiss made by the mod. Snow is flakes falling at about a metre a
  second, carried about by turbulence. Dust blows along the ground in Duna's storms.
  * **Sounds on a craft** (since 0.5.0). The rain's hiss grows louder the faster a craft goes through it (more drops
    meet it), and from the cockpit it is the drumming of the drops on its shell: louder than the rain outside, the hiss
    above some 1.8 kHz taken off by the walls; hail rattles louder and duller there too (above 3 kHz taken off). And the
    air rushing past a craft in flight (`Wind's sound`): a rushing noise as loud as the air presses on it, from half a
    kilopascal of dynamic pressure (a light aeroplane's) to some thirty (a rocket's near its hardest), higher in pitch
    the faster it goes, heard while the camera goes along with the craft and muffled from the cockpit; none in a vacuum
    or under fast time warp. Measured in the game (2026-10-18): the test rocket let fall from 12 km, recorded from 9 km
    as it sped from 220 to 330 m/s: the rush rose from -50 to -39 dB a second; with `Wind's sound` at nought, silence.
  * **How they are lit** (since 0.2.0). A drop is a lens: it shows a small, upside-down, wide-angle picture of
    what is round it, the sky above all, and none of what is straight behind it (Garg and Nayar). Smeared into a
    streak it covers what is behind for only the moment it passes, and adds its little picture: so drops are drawn
    *added* to the picture (the game's additive particle shader), as bright as a fifth of the light from the half
    of the world in front of the camera (the scene's ambient light, as Natural Light sets it, facing the way the
    camera looks: mostly sky looking up, mostly ground looking down), and glinting towards the sun where the sun
    is out. They show as fine silvery lines against anything darker than the sky and hardly at all against the sky,
    never as dark smears. (In 0.1.0 they were laid over the picture in the colour of the light round the camera,
    which by day is darker than the sky behind: dark smears.)
  * A flake throws back most of the light on it, every way: it is drawn as bright as white snow on the ground in
    the same light, lit from above by the sky, from behind the camera, and by the sun (brighter on the side the sun
    is, with a glint towards it). Against a bright sky it is no brighter than the sky, and greyer looking up into
    it, as real snow is; against anything darker, and against the veil of the snow itself, white.
  * **Drops on the camera's glass** (`Wet.cs`, `Drops.cs`): each drop that lands sits as a cap of water, held by
    the glass until gravity, the camera's own jolts and the air past the glass push it harder than the glass holds it;
    then it runs, leaving a wet track that holds the next ones less. The air past the glass is the weather's wind,
    gusts and all, less the camera's own motion. Looking across a strong wind, the few drops the glass catches are
    swept across it (a 2 mm drop starts to run at about 20 m/s of air, larger ones sooner); looking into it, the
    wind-driven rain comes at the glass and gathers on it, spreading out from the middle; with the wind behind the
    camera, the glass lies in the lee of the camera's own body, where the air is slow and turns back on itself, and
    its drops stay where they are (since 2026-10-18: the owner's "the wind should blow accordingly on the raindrops on
    the camera"). Seen in a held hurricane at the pad, 30-47 m/s: into the wind 109 drops landing at 226 a second, a
    third of them running; across it 3 to 10 drops, nearly all running; in the lee 45, none running.
    Under water the glass is all water and holds no drops; coming up out of it, it carries a sheet of water up with it,
    the thicker the faster it is drawn out (Landau and Levich's rule for a plate drawn out of a liquid: for water a tenth
    of a millimetre at half a metre a second, more than half a millimetre at eight), which mostly runs straight off and
    breaks into drops as it thins: a camera that comes out and goes on fast is clear in a moment, one left where a wave
    fell away from it is beaded (since 0.5.0; where the water stands is Natural Ocean's, waves and all, where that mod is
    installed). In orbit none land: the rain is taken as falling only under the cloud it falls from (until 2026-10-18,
    from 200 km over a hurricane's eye, rings of drops were scattered over the picture).
  * **The distance** is Natural Light's (0.10.0): beyond the 24 m of drops and flakes, it veils what the camera
    sees by as much as the weather says one can see (`WeatherHere.Seeing`), up to the weather's top (the cloud
    base in rain and snow), in the light of the sky and the ground and brighter towards the sun. In thick snow
    the hills whiten into the distance; in heavy rain the far side of the pad greys out.
* **Lightning** (`Lightning.cs`): when each storm flashes is part of the weather (from the storm and the clock),
  several times a minute for a strong one, most within the cloud; each flash is announced through
  `Keystone.Weather.Flashed` (our clouds light themselves from inside by it: until a mend in 0.2.2, not yet looked at
  in the game, they put that light at the wrong longitude, see the clouds' page). A flash to the ground is drawn as a crooked, branching
  channel that flickers through its strokes: a core some three pixels wide at any distance, added to the picture at
  more than twice white in its middle so that a pixel and a half of it stays white through the game's smoothing of
  thin lines (until 0.2.2 it was two thirds of a pixel of white, which the smoothing left a quarter-grey hair), a
  glow of some twenty pixels round it, and the channel still glowing for about a tenth of a second after each stroke,
  as a real one does; the scene is lit from it; its thunder is made from the channel's shape (each length of it heard
  after its own distance over the speed of sound, high notes lost with distance, a rumble, echoes off the ground)
  and comes as late as the distance makes it. A craft in a storm, or climbing fast through cold cloud with its
  engines burning, can be struck: a flash, a hot spot on the part struck, and its stability assist dropping out
  for two seconds. **Lightning can strike craft** off forbids it. On a world with no ground under its air (Jool)
  every flash is within the cloud (since 0.2.2; three in ten of a strong storm's had gone down to the height the
  model takes for ground where it knows none).
* **Dust devils** (`Devils.cs`, since 0.5.0): the whirlwinds of a hot, still afternoon over dry ground. The ground under a
  high sun warms the air on it far beyond the air above; the warm air rises in plumes, and a plume that draws in air turning
  a little spins up as it narrows, lifting the loose dust in a column a few metres to some tens across and tens to hundreds
  high, moving with the wind. On Earth's deserts they come from late morning to late afternoon, most at two or three o'clock,
  in light winds; on Mars the rovers filmed tens a day in Gusev's summer, larger, some hundreds of metres high, their tracks
  criss-crossing the ground ([Research](Research)). Here: between about 10:30 and 16:30 by the sun (most at 13:30), the
  sun more than thirty degrees up, little low cloud, no rain, a ten-metre wind under six to eight metres a second, dry
  ground (all of Duna but its poles; Kerbin's deserts and badlands). The ground is divided into squares (700 m on Duna,
  900 m on Kerbin), and each square in each four minutes has a devil or not by a number worked out from where and when it is
  (the same every time, so a quickload brings the same ones back), more the hotter and stiller the afternoon: on Duna 6 to
  22 m across and 250 to 700 m high, on Kerbin 2.5 to 6 m and 80 to 220 m. Each lasts two to three and a half minutes,
  growing and dying away over half a minute, and goes with the wind with a wander of its own. The two nearest within 4 km of
  the camera are drawn by Volumetric Explosions (0.8.0 or later) as dust lifted by a whirl: its thermal's puffs, faster up the
  middle, narrower than a cloud's, wide and thin enough to read as one haze, and the ground's own colour, living until they
  have nearly reached the column's top. Without that mod, or with an older one, none is drawn. The weather report says how
  many are near.
* **Lying snow** (`Snow.cs`, `snow.glsl`, since 0.5.0): after snow has fallen where it is cold enough, the ground white
  until it thaws. Snow settles where the ground is at or below freezing and melts by how far the air is above it, a few
  millimetres of water a day for each degree (the snow-melt models of hydrology put it at 3 to 8; here 0.2 mm an hour, a
  little under 5 a day), rain on snow a little more. Fresh snow is a tenth water and settles in a day or two to a third.
  Higher up it is colder, by 6.5 degrees a kilometre, so the snow lies from a line on the hills and deeper above it. The
  weather model's own past at the camera's place is asked for, hour by hour over the last three days (its sky is a sum of
  systems and cells that move with time, so any hour gone can be had again; and a weather held in the settings is held for
  the past too), for eight heights above the sea 400 m apart, the camera's ground among the lowest; then it is brought on as
  the game's time goes. What falls: the model's 0 to 1 as water about 50 mm an hour times its square (drizzle half a
  millimetre an hour, steady rain four, heavy eighteen, a cloudburst fifty), as snow by the model's own rule at each height's
  temperature. Drawn over the picture of the ground as the game made it, on the near camera's and the far one's, before
  anything in the air: on what faces up (it slides off what is steeper than about fifty-five degrees, so cliffs stand dark
  among the white), in patches while it is thin (tufts and stones show through until it is deeper than they stand, the
  hollows filling first; white all over at about ten centimetres), not on the sea, the sky or the craft (their boxes are
  given). It is lit by the light the picture itself shows there: what the game drew is the ground's own colour lit by that
  light, shadows and the clouds' shade included, so the snow is that light times the snow's whiteness (four fifths), the
  sun's colour where the sun is on it and the sky's in shadow (snow in shade is blue), by day never darker than snow in the
  shade nor brighter than white in the sun and sky there, by night as bright as the lamps make it. Not from orbit: the planet
  seen from there is the game's own far picture of it. On the Mac for now: its shader for Windows is built on the PC.
* **Drifting snow** (`Drift.cs`, since 0.5.0): lying snow blown along the ground. It starts to move when the wind at 10 m
  passes a threshold: some 4 to 5 m/s for new, cold, dry snow, about 7.7 for older dry snow, about 9.9 for wet snow, whose
  grains are bound by its water (Li and Pomeroy 1997, on the Canadian prairies; Liston and others 2007); above freezing,
  none. Most of it hops along a layer a few millimetres to fifteen centimetres deep at about half the wind's speed at 10 m,
  some carried up a metre or two in a strong wind, gathered into streamers along the wind by the slow streaks of the air next
  to the ground (Watanabe and others 2024), which wander from side to side and come and go. Here tufts of fine grains drawn as
  strokes stretched along their way (as the falling snow is), let go near the ground round the camera along nine wandering
  streamers, carried by the wind near the ground with its gusts. Judged in motion (2026-10-19): drawn at most a fifth opaque in
  one flat shade, the drift changed a sunlit pixel of lying snow by two to four parts in a hundred and could not be seen at
  all; real drifting snow shows by its make (the WMO Cloud Atlas photograph: a low white veil streaming over the field, below
  eye level). So each tuft is now denser along its streamer's middle and thinner to its edges (opacity 0.16 to 0.42 there,
  less off it), from as bright as the snow in that light down to about three quarters of it (a tuft's shaded side, the lowest
  greyer, in the streamer's own shade), 0.18 to 0.7 m across, and drawn out three times its size and a sixteenth of a second
  of its way: round puffs, seen against the sky off a raised floor, read as little clouds. Seen from beside the pad and across
  the field: a streaky veil streaming low over the snow. Only with the camera within 60 m of the ground. The game's own
  particles: on Windows too.
* **Fog and dust in the air** are veiled by Natural Light (0.10.0) from how far the weather says one can see, as
  thick as that up to the fog's or the dust storm's top and thinning out above, in the dust's own colour (the
  ground's, deepened) for dust; as volumes with shape they are for the clouds to draw: the weather gives them a Fog
  or Dust layer lying on the ground. (Unity's own fog was tried: the game's shaders were built without it, and it
  shows nothing.)
* **Smoke in the wind**: the explosions' air (Volumetric Explosions 0.5) asks the weather for the wind at each
  patch of air when it is made and twice a second after (`Feed.cs`, `Sources.Wind`), and its gusts are made as
  strong as the weather's. What it is given is the mean wind at the patch's own height above the ground itself
  (the boundary layer's profile: next to nothing just over the ground, about four fifths of the 10 m wind 2 m up on
  a sunny afternoon, under two thirds on a still night) and the gusts' size there, so the explosions must take no
  profile of their own off it. (Before 0.2.0 it was the 10 m wind at any height.)

## Sound in the air (0.6.0)

Two things the air does to the sound of craft passing the camera, worked out for every camera (Camera Tools gives its fly-bys
both):

* **Doppler.** A craft's own sounds (its engines' roar, its parts') are pitched by c / (c - v): v its speed towards the camera
  through the air, c the speed of sound where the camera is. The pitch the game gives each sound is kept as its own (and noticed
  when the game changes it, as it does with the throttle); Unity's own Doppler, from how each sound's transform moves, is held off
  (the game's moving of the whole world makes it nonsense). Measured on a launch watched from beside the pad: x0.92 as the rocket
  drew away at 32 m/s, x0.78 at 97, x0.63 at 203, x0.56 at 272. A camera that goes with the craft (the game's own, following it)
  hears it unchanged; nothing is done in the map view.
* **Sonic booms.** A craft faster than sound drags behind it a cone of shock at the angle whose sine is one over its Mach number;
  where that cone sweeps over the camera (the camera behind the craft and within that angle of the line it leaves, having been
  outside it), the boom: an N-wave, a sharp rise (tens of microseconds close by, smeared towards a millisecond over kilometres), a
  fall through the ambient pressure to as far below it, a sharp rise back, the two shocks a "ba-boom" as far apart as the wave is
  long (Whitham's far-field rule: longer for a longer craft, further off, and faster); as loud as the overpressure of the far field,
  (M^2 - 1)^(1/8) L^(3/4) r^(-3/4), weaker in thin air; dulled with distance; the ground's echo a few milliseconds after it, and the
  sky's rumble dying over a second. Tried with a craft that is not there passed by the camera (the development build's
  Probe.Pass): Mach 1.8, 250 m over, heard 3.5 s on, 450 m from it, a wave of 55 ms; Mach 3.2, 2.5 km up, 8 km off, 198 ms and
  duller. A camera going with the craft is inside its cone all along and hears none, as a pilot does; nor does one at the pad as
  a rocket goes through the speed of sound above it (its cone opens behind it).

## Launch weather

`Launch.cs`: go or no go for the pad the craft stands on (or the space centre's), by rules adapted from NASA's
for a crewed Falcon 9: the sustained wind 49 m up the pad no more than 13.4 m/s (30 mph); the wind's change with
height between half and one and a half times the jet's height no more than 8 m/s a kilometre; no lightning within
18.5 km (10 nautical miles) in the last 30 minutes; no storm's anvil within 18.5 km; no precipitation at the pad;
no layer of cloud more than 1,400 m thick that reaches freezing; no heaped cloud whose top is above freezing.
The forecast judges the same rules every ten minutes for three hours, and how likely a "no go" is from the
weather a little earlier, later and to either side. All of it is worked out off the game's thread.

## A city's real weather

`City.cs`: a city typed on the page is looked up with Open-Meteo's geocoding service, and its weather now
(cloud at three heights, precipitation, snowfall, the weather code, temperature, wind, gusts) fetched from its
forecast service, every quarter of an hour while the game runs. It is kept in the mod's settings (as plain
figures), so it is there at the next start before anything is fetched. Round Kerbin's space centre (in full
within 500 km, gone by 800) the weather becomes it: the layers' cover, the rain or snow, the wind and its gusts,
fog for a foggy code, storms for a thundery one. Nothing else is sent; an empty box sends nothing. Open-Meteo is
free for uses like this, needs no key, and its data are CC BY 4.0.

## For other mods

Through Keystone 0.7's `Weather` (see Keystone's page for mod authors): `At` (the clouds in three layers with
their kind, cover, base, top and wetness; rain, snow, storms, fog, dust, how far one can see, the wind at 10 m,
its gusts, how the clouds drift, the temperature), `Cloud` (the pattern of the clouds at a point: heads of
cumulus about two kilometres apart, sheets with gaps, wisps of cirrus, storm towers with anvils), `Cells` (the
storms and showers near a place), `Wind` (at a point, gusts and all), `Shade` (how the clouds dim the sun and the
sky), `Flashed` and `Recent` (lightning). `At`, `Cloud` and `Cells` may be asked from any thread (`Cloud` costs
about 15 microseconds, `At` a few microseconds once the place is known, a quarter to half a millisecond for a new
one: most of that is finding the storms about the place, and the wind over it).

For what has to ask at very many places at one moment there is, inside the mod, `Model.Atlas` (since 0.2.2; the
clouds' map of the planet uses it): every storm and shower on the world found once and sorted into squares of
latitude and longitude, after which the clouds and what falls at a place (no wind) cost about what the large fields
alone do, and are the same to the last figure as `At` gives (checked outside the game at 126,000 places: see
[What was tested](What-was-tested)). It is not in Keystone's interface: another mod that wants the weather of a
whole world asks `At` place by place, as before.

**A planet pack's own climates** (since 0.5.0): a config node `NATURAL_WEATHER_CLIMATE` with a world's name as `body` and any
of the numbers of its climate by name (`src/NaturalWeather/World.cs`, `Climate`: how wet, how much low, middle and high cloud,
a deck and its base and top, a low sheet under the deck, storms, lightning, fogs, the cloud tops, the jet's height and
speed, the winds, how calm, how large the systems, whether what falls is water, how readily fair-weather cumulus forms),
each over the world's own: read once the game has loaded its configs, and given to worlds already made. Real Worlds uses it
for Venus (its deck alone, 48 to 70 km, where Eve's had a low sheet under it), Titan and Mars, whose places are Eve's,
Laythe's and Duna's. Eve's and Jool's low sheets under their decks are numbers of their climates now, not their names'.

From Keystone 0.9.0 two more of Keystone's are used. `Keystone.Water`: where the water stands (with its waves), which a sea
mod answers for (Natural Ocean does), to tell whether the camera's glass is under water; with an older Keystone the sea
mod is looked up by name, as before. `Keystone.FarMotion`: the clouds hand over their picture and its distances each frame, so
that the smoothing between frames (TUFX's temporal antialiasing) takes the clouds' own motion and not that of a point on
the far camera's far plane (on a fast climb the clouds' and the far sea's history was fetched from the wrong place); with
a Keystone without it the clouds go on as before.

The AI Bridge (which does not need this mod) finds `NaturalWeather.Bridge` by name: its "weather" call, a line in
"status", and the wind on the craft for its ascent (it keeps near the airflow through the air, not over the
ground) and its braking through air.

## What it costs

Measured in the game on 2026-10-09 (development build, Apple M5 Pro): working out the large fields at a place
10 µs, the clouds at a place 20 µs, the pattern of the clouds at a point 15 µs, the gusts at a point 14 µs, the
storms within 25 km 0.45 ms, everything about a new place 0.5 ms (each place is kept for two seconds). The wind on
the craft being flown: seven points a physics step, about 0.1 ms a frame. Rain's particles run in Unity's own
code. Not yet measured: the frame rate with heavy rain, many lamps, or a storm overhead.

Measured again on the evening of 2026-10-10 (the same machine, a quieter game): the large fields at a place 4.6 µs,
the clouds at a place 11 to 13 µs, the storms within 25 km 0.20 ms, everything about a new place 0.22 ms. The clouds'
map of the planet, 32,768 places: 0.32 s of a thread for Kerbin by the atlas, where asking each place by itself is
seven seconds at that rate (see [Clouds](Clouds), "0.2.2").

Measured on 2026-10-20 with the development tracer (Smooth Running's look at time warp, the map view and the editor; see
its wiki's How it works), and mended in 0.5.0:

* **Lying snow was worked out from orbit,** where it is never drawn: as the craft went on, the last three days at each new
  place were worked out again, four hours a frame, 20 to 23 ms of every frame of a time warp. Now nothing of it is worked out
  above the air, and under time warp two hours a frame (it catches up when the warp ends).
* **A place's weather, and a region's storms and showers, were made on the game's thread when first asked for:** each new
  stretch of time (two seconds for a place, ten for a region) cost whoever asked first 3 to 15 ms, the lightning's schedule
  every ten seconds and the wind on the craft and the light under the clouds every two, a hitch each time, and in the map
  view the most of its long frames. Now the next stretch is made ahead on another thread, so that the frame the clock comes
  to it in finds it made. Under time warp the clock outruns that (at x1000 a frame is sixteen seconds of the game's time,
  and ten places were made in one frame, 12 to 28 ms): there the game's thread takes the place's last weather, if no more
  than a quarter of a second's worth of the warp old, while the one asked for is made on another thread.
* **The icing worked out the storms within 30 km of the craft afresh every half second** (10 ms a time): it now takes the
  region's, as the model keeps them.
* **The look through the whole scene for EVE's clouds** (to hide them where this mod draws its own) ran again whenever the
  camera had moved 3 km, and so in every frame of a time warp from orbit: 5 to 58 ms. That rule was there only for EVE's
  puffs, which are now found among the world's own children every frame by their holder's name (each child's name read
  once) and hidden whole; the whole search runs again only when the camera's height crosses a power of two of kilometres
  (EVE changes its flat layer and its ground shadow by height) and on its clock. Measured on 2026-10-20 in orbit under time
  warp (development build): EVE's part of the frame 4.42 ms on the whole and 6.11 at worst before, 0.017 and 0.09 after; at
  1x, 0.034 and 4.52 before, 0.015 and 0.03 after.

Measured on 2026-10-18 and 19, and mended in 0.5.0:

* **The storms within sight were found once a second on the game's thread** (3.9 ms), and EVE's clouds looked for every
  four seconds through every renderer in the scene (4.3 ms): a hitch each time. The storms are now found on a thread of
  their own (the weather's own model, which any thread may ask; the nearest six sorted when it is done): their worst frame
  3.85 to 0.03 ms. EVE's are looked for again in four seconds only while new ones are found, then after 8, 16 ... up to two
  minutes, and at once when the camera's height crosses a power of two of kilometres (eight times on the way to orbit).
* **The clouds' frame made garbage** (the storms' two arrays and the words of its report made new every frame): kept, the
  words twice a second.
* **The weather's map was made coarse when the computer was busy** (every other dot whenever the last map had taken over a
  second: here 0.81 to 0.98 s, 1.6 to 2.1 s with every core busy), and each coarse map moved the clouds in sight by half a dot
  (some 7 km): seen as a jump. Now always every dot, but under a time warp over ten times.
* **The new cover** (above) costs about twice the old a place: 51 µs against 23; the world's map 1.1 s on its own thread.
