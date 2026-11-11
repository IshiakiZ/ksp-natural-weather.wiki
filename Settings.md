# Settings

In the Keystone window (the keystone button on the game's toolbar, or Option-K on a Mac, Alt-K elsewhere),
on Natural Weather's page. Under the settings the page shows the weather where the craft is (or at the space
centre), the launch go / no go with its rules and forecast, and the box for a city.

Since 0.7.0 (with Keystone 0.11.0) the page has two views, **Simple** and **Advanced**, at its head. Simple shows the
settings most worth knowing; Advanced shows the fine details as well (marked *Advanced* below), each under the setting it
refines, and a line at the foot of the Simple view says how many there are. Each fine slider is 1 as installed: a multiple
of what the mod does, so moving one changes that one thing alone. Searching the window finds fine details in either view.
With an older Keystone every setting is shown.

| Setting | Installed as | |
| --- | --- | --- |
| Natural Weather | on | off: still air and clear skies everywhere, as the game has it |
| **The weather** | | |
| Weather | As it comes | or one kind held everywhere: Clear, Fair, Cloudy, Overcast, Rain, Storm, Fog, Snow, Windy, Dust storm, Freezing rain, Ice pellets, Hailstorm (eased in over a minute or two); or one of the violent kinds, Downburst, Tornado, Waterspout, Hurricane, Squall line, put on Kerbin where it can be seen from the space centre |
| Bad weather | 0.25 | how often the weather turns bad: 0 never, 0.25 mostly fair, 0.5 like a temperate coast, 1 stormy |
| How fast it changes | 1 | how quickly weather systems, storms and fog come and go |
| Wind | 1 | how strong the wind is, everywhere |
| Gusts | 1 | how rough the air is |
| **Worlds** | | |
| Kerbin, Laythe, Duna, Eve, Jool | on | weather on each |
| Other worlds with air | on | worlds a planet pack adds |
| **What it does** | | |
| Wind moves craft | on | off: the weather is only seen, never felt |
| Wind can tip landed craft | on | off: craft standing on the ground or the sea feel no wind |
| Lightning can strike craft | on | off: no strikes |
| Large hail can break panels | on | stones of 20 mm and more break deployed solar panels, aerials and radiators; off: hail is only seen and heard |
| Ice on craft | on | in cloud colder than freezing, in freezing rain and in freezing fog, ice builds on a craft: it is heavier, drags more, and its wings lift less; speed, engines and warmer air melt it off |
| **What is drawn** | | |
| Cloud light | on | cloud dims the sun and greys the sky (with Natural Light) |
| Smoke in the wind | on | smoke and explosions (Volumetric Explosions) drift in the weather's wind |
| Rain, snow, hail | on | what falls, drawn round the camera: rain, snow, ice pellets and hail |
| *Advanced:* How many raindrops fall | 1 | how many drops are drawn falling past the camera, 0.2 to 3 times as many as the rain has (a downpour is some thousands in view at once). At 3 they cost about 0.7 ms a frame more (measured on Windows in a held downpour) |
| *Advanced:* How long their streaks are | 1 | how far each falling drop is smeared along its way, 0.25 to 3: 1 as a film camera smears it at 24 frames a second (over a 48th of a second) |
| *Advanced:* How bright the rain is | 1 | how much of the light about it each drop bends towards the eye, 0.25 to 3: more shows the rain against a bright sky |
| *Advanced:* How many flakes fall | 1 | how many snowflakes are drawn, 0.2 to 3 times as many as the snow has |
| *Advanced:* How big the flakes are | 1 | how large each snowflake is drawn, 0.5 to 2.5 |
| *Advanced:* Splashes | on | raindrops splash where they strike the ground, the pad, the buildings or a craft near the camera (none while the camera goes fast) |
| *Advanced:* Rainbows | on | a rainbow in sunshine with rain about, opposite the sun |
| Drops on the camera | on | rain leaves drops on the camera's glass: they sit, run and dry, blown by the air past the glass (since 0.5.0 none in the lee of the camera's own body with the wind behind it; none under water, a sheet of water breaking into drops on coming out; none in orbit); off: the glass stays clear |
| *Advanced:* How much rain gathers on the glass | 1 | how many drops land on the glass, 0 (none) to 4 times as many as the rain that comes at its face brings. Filmed in a held downpour looking up into it: 22 drops landing a second at 1, 70 at 3, none at 0 |
| *Advanced:* How big the drops on it are | 1 | how large each drop that lands is, 0.5 to 2 times the rain's own sizes (most under a millimetre across) |
| *Advanced:* How fast the glass dries | 1 | how quickly the drops dry from their edges and the wet tracks they leave fade, 0.2 to 5: a minute or two for a millimetre drop out of the rain, as installed |
| *Advanced:* How the air moves them | 1 | how hard the air streaming past the glass pushes the drops along it, 0 (they run only downhill) to 3 |
| *Advanced:* How readily they run down | 1 | how hard their weight pulls the drops down the glass, 0 (none runs by its weight) to 3 (smaller drops run too) |
| Wet ground | on | where rain has fallen the ground is darker and shines, and water stands on level ground until it dries |
| *Advanced:* How wet the ground looks | 1 | how dark and glossy rain makes the ground against how much has fallen, 0 to 2 |
| *Advanced:* Standing water | 1 | how much water stands on level ground in heavy rain, 0 to 2 |
| *Advanced:* How fast the ground dries | 1 | how quickly the ground dries once the rain stops, 0.2 to 5: as installed its wetness falls by two thirds in a quarter of an hour, the standing water's in ten minutes |
| Lightning | on | the flashes drawn and the scene lit by them |
| *Advanced:* How bright lightning is | 1 | the bolts, and the light they throw on the clouds and the ground, 0.25 to 3 |
| Thunder | 0.8 | how loud |
| Rain's sound | 0.6 | how loud (since 0.5.0 louder the faster a craft goes through it; from the cockpit, the drumming on its shell) |
| Wind's sound | 0.4 | how loud the wind is near the ground, in gusts; and (since 0.5.0) the air rushing past a craft in flight, as hard as it presses on it |
| Doppler | on | (since 0.6.0) a passing craft's sounds come in higher and fall away lower, by how fast it comes and goes against the speed of sound; a camera going with the craft hears it unchanged |
| Sonic booms | on | (since 0.6.0) where a craft faster than sound sweeps its cone of shock over the camera, the boom: its double crack, as loud as the craft is long against how far off it passes, dulled with distance; a camera going with the craft hears none |
| Lying snow | on | (since 0.5.0) where snow has fallen in the last days and it has stayed cold enough, the ground lies white: in patches while it is thin, from a line on the hills and deeper higher up, until it thaws; and in a wind its fine snow drifts along the ground in streamers. Seen from the ground and the air, not from orbit. The white ground on the Mac for now (its Windows shader is built on the PC); the drifting everywhere |
| Fog | on | |
| Dust | on | dust storms (Duna) |
| Dust devils | on | (since 0.5.0) whirlwinds of dust on hot, still afternoons over dry ground, on Duna and in Kerbin's deserts; drawn by Volumetric Explosions 0.8.0 or later |
| **A real city's weather** | | |
| Use the city's weather | on | with a city typed in the box below, Kerbin's weather round the space centre is that city's |

The clouds' own settings are on the same page, under "Clouds":

| Setting | Installed as | |
| --- | --- | --- |
| Clouds | on | the mod's own clouds, drawn as volumes the light goes into, with their shadows; off: none (and EVE's come back; Blackrack's too, and the weather near you then goes by his, the mod's own rain and wet ground drawn in place of his) |
| Cloud detail | middle | "lower" draws them as far and as tall in longer steps and a smaller picture (since 0.2.2: before, it drew no storm towers); "higher" walks further before giving up and draws the cloud about the camera in a larger picture. Keystone's "Set for speed" (Keystone 0.9.0) puts it at "lower" |
| How much cloud | 1 | more or less cloud than the weather says |
| How thick | 1 | how dense a cloud is inside: thicker clouds are darker underneath and hide more |
| How bright | 1 | how bright the clouds are in the light they are in |
| A craft stirs the cloud it goes through | on | the craft you fly leaves a wake in cloud, and a hole where its engines burnt the cloud off; it closes over in some minutes |
| Their shadows | on | on the ground, on buildings and on craft (since 0.5.0 in each heap's own shape, and lit by the sky: blue-grey) |
| Heaps built of lumps | on | fair-weather heaps and the taller ones made beforehand of lumps upon lumps (cauliflowers); off: carved from noise, as before 0.3.0 |
| Nearest heaps made as smoke is made (a trial) | off | the three heaps nearest you built of rising thermals in Volumetric Explosions' engine (0.6.3 or later): a trial |
| Hide EVE's clouds where these are drawn | on | EVE's flat cloud layer, its puffs and its cloud shadows hidden on that world (its city lights stay). Since 0.5.0 from the first frame on a world, whether or not a cloud is in sight, and kept hidden while ours are briefly off (the map getting ready after a load, no cloud in sight); they come back when ours are switched off, this is switched off, the mod finds no shader of its own, in the map view, or in another scene or world |

**The city box** sends what is typed in it to Open-Meteo (open-meteo.com), to find the city and fetch its
weather, every quarter of an hour while the game runs; nothing else is sent, and nothing at all while it is
empty. "Forget" empties it. The city, where it is and its last weather are kept in the settings file, so they
are there at the next start.
