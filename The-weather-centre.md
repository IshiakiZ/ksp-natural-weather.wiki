# The weather centre

(Since 0.6.0.) A window with the weather as a forecaster's tools show it, opened by **Alt-Y** (Option-Y on a Mac; the key is a
setting) or the button on Natural Weather's page in Keystone, in flight and at the space centre. Everything in it is the mod's
own weather, worked out from the place and the clock as the weather itself is: so a map of an hour ahead is the weather that
will come, and a storm's path is the path it will take. It is worked out on other threads while the window is open, and not at
all while it is shut.

## Now

The observation where the craft is (or at the space centre) as a **METAR**, the report automatic weather stations give pilots,
and the same in words: the station (KKSC at the space centre, KISL at the island airfield, ZZZZ elsewhere: no station, the
craft's own reading), the day and time, the wind (where from, to ten degrees, in knots, and its gust), the visibility, what is
falling (+ heavy, - light; RA, SN, SH, TS, FZ, FG, BR ...), the cloud layers (FEW, SCT, BKN, OVC, bases in hundreds of feet above
the ground; CB for a thunderstorm's), the temperature and dew point, the pressure at sea level (Q, hPa), and remarks on storms
near by. Then warnings (violent weather, icing, lightning) and the launch weather.

## Map

Round the place at 100, 400 or 1600 km across, distances and bearings from the place true (an azimuthal equidistant map, north
up), or the whole world. On Kerbin 400 km is 38 degrees of the world, and 1600 km half of it. Layers:

* **Satellite:** infrared (the cloud tops by how cold they are: the higher, the whiter; warm ground dark), day and night; or
  visible (the sunlit side as a camera sees it, the clouds by how thick they are).
* **Radar:** what falls as a weather radar's reflectivity, in the National Weather Service's colours: the model's rain (0.1 a
  drizzle, 0.3 steady, 0.6 heavy, 1 a cloudburst of 50 mm an hour) as 50 mm an hour times its square, then Marshall and Palmer's
  Z = 200 R^1.6 (18, 34, 43 and 50 dBZ); snow by Z = 2000 S^2, in blues; freezing rain and ice pellets in pinks; hail at 55 and
  more. Each storm cell drawn as a radar sees one: ragged, drawn out along its way, its core towards its front.
* **Pressure and fronts:** the surface analysis. The model has no pressure of its own, so it is made the way its wind is: the
  prevailing wind for the latitude, integrated across the latitudes (the balance of the pressure's push and the world's turning:
  the subtropical highs, the stormy latitudes' lows), and the field the systems' wind is the gradient of, at the scale that
  balance gives that wind; a tropical cyclone's own low from its wind (1.5 times the air's density by its wind squared, Holland's
  profile). Smoothed over some 40 km, as the model's wind sees it. So the isobars (every 1, 2 or 4 hPa by the map's size) run
  along the wind that blows, closer where it blows harder. H and L with their pressure; each low's fronts where its cloud is
  (cold: blue triangles; warm: red half-discs; occluded: purple), wound round it as its cloud is; squall lines dashed.
* **Wind:** barbs at 10 m (a short barb 5 knots, a long one 10, a pennant 50).
* **Lightning:** as the storms flash (the rule the lightning itself goes by), each strike coloured by its age; off at first.
* **Paths and tracks:** each low's, tropical cyclone's and squall line's path from six hours back to twelve ahead (a cyclone's a
  day), marked every three hours; and the storms' tracks as a radar follows them, their last hour and their next in quarters,
  with when one will reach the place.
* **Temperature** at the ground, and the freezing line.

A time slider from three hours back to a day ahead, and a loop. Pointing at the map gives the weather there in words.

## Forecast

The next day (four of Kerbin's) a quarter of an hour at a time, as a meteogram: the temperature and dew point, the pressure,
the cloud by layer, what falls and the chance of it (how much of the ground within 12 km has it in each hour: as a forecaster
gives it, rain somewhere in the area), thunder, the wind and its gusts and its way; night shaded. And a **TAF**, the aviation
forecast: the weather at first in a METAR's groups, then FM (from) each time it changes as a pilot would care, and PROB30 or
PROB40 for thunderstorms.

## Sounding

The air above the place, as a weather balloon's sounding is drawn on a skew-T (against height here): the temperature and dew
point, a parcel lifted from the ground (dry to its cloud base, moist above) and the energy a storm could draw on where it is the
warmer (CAPE, shaded; CIN below), the cloud layers, the freezing level, the wind by height, icing, the jet stream, and the
shear of the lowest six kilometres (what kind of storm the CAPE would make). The air's temperature with height is the game's own,
by the latitude, with the sun's warmth of the ground mixed through the lowest kilometre. **Good to know:** the game's own Kerbin is
colder aloft than the Earth's tropics (some -52 °C at 10 km over the space centre against about -43), so on a hot afternoon its
CAPE comes out very large, 5,000 J/kg and more. It is the game's air, shown as it is.

## Storms

Every low of the middle latitudes, tropical cyclone and squall line on the world, nearest first, and the storms, tornadoes and
waterspouts within 100 km: where each is, how strong (a low's pressure and whether it is deepening or filling; a cyclone's
category, wind and pressure; a storm's tops, rain and hail), which way it goes, and how near it will come, and when.

## What it costs

A map is worked out in about 0.6 s at 100 and 400 km, 1.2 s at 1600 km and the whole world (on four threads, the Mac M-series),
once a minute while the window is on the map, or every step of the loop. The forecast about once every half minute, the
sounding every ten seconds, the storms every five. Its pictures' arrays are kept and drawn on again, not thrown away. Nothing is
worked out while the window is shut.
