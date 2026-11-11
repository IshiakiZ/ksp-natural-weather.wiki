# Limits

* **Clouds are not this part's to draw.** The weather says where cloud is, of what kind, how high and how wet
  (Keystone's `Weather`); our own volumetric clouds draw it (made alongside, in the same mod). Without them the
  sky stays as Scatterer and EVE paint it: rain, lightning and the dimmed light of an overcast then come out of
  a blue sky.
* **Fog and dust with a shape of their own (a bank of fog, a wall of dust) are for the clouds.** Unity's own fog
  was tried: the game's shaders were built without it and it shows nothing. The weather gives a Fog or a Dust
  layer lying on the ground, how far one can see, and dims the sun by them; Natural Light (0.10.0) veils the
  distance by as much, the same all round the camera; blowing dust is drawn near the ground in Duna's storms.
* **Cloud light and the veil of the distance need Natural Light** (0.10.0 for the light as on real days, the eye
  opening for it and the veil; 0.8.1 for the first cloud light). Without it the sun and the sky are as the game
  has them whatever the cloud, and rain and snow are seen only in the 24 m about the camera. The veil is a
  shader of Natural Light's own, built for Direct3D as well; seen on Windows in rain, fog and snow.
* **Wind moves craft only with the Harmony mod.** Where another mod has taken over the game's drag sums (the
  Kerbal Weather Project, Advanced Atmosphere Tools, both through ModularFlightIntegrator), the change made
  there does nothing and that mod's wind is the one: ours then stands aside altogether (wings too), so that no
  craft feels two winds. With FAR installed the game's own
  aerodynamics are not used, and the weather's wind is handed to FAR's own wind function instead (WindAPI, where
  it is installed, adds it to its other winds): written by FAR's published interface, **not tried** (FAR is not
  installed here).
* **The navball's prograde marker is over the ground**, as the game has it: in a strong wind the air comes from
  elsewhere. The AI Bridge's "weather" call gives the airspeed.
* **The AI Bridge flies by the air** (since this mod's 0.2.0): its aeroplanes hold airspeed, rotate at an airspeed,
  keep their stall margins in airspeed and point the nose along the airflow (crabbing into a crosswind), as its
  ascent and its braking through air already did; the speed over the ground is kept for taxiing, the roll-out,
  the stop and the glide slope (a path over the ground). Not yet flown in a strong wind.
* **Rain is seen nearest the camera**: drops are drawn in a box 24 m about it (beyond that a real drop is too thin
  to see), and beyond them Natural Light greys the distance by the weather where the camera is; the grey curtains
  under a storm some way off are the clouds' to draw. A drop is a faint streak added to the picture in the game's
  own particle shader, as bright as the light in front of the camera: not a refraction of what is behind it.
* **Lying snow** is drawn on Windows too (since 2026-10-20, its shader built there; seen on Direct3D 11 and OpenGL). It is
  not seen from orbit, where the planet is the game's own far picture,
  and nothing of it is worked out there. **Drifting snow** is drawn only with the camera within 60 m of the ground; judged
  in motion on 2026-10-19 and made to show (its tufts denser along each streamer's middle, greyer in their depths, drawn
  out along the wind): a streaky veil streaming low over the snow, not yet seen by the owner.
* **Lightning within a cloud** lights the scene and is heard, but its channel is not drawn (the cloud hides it);
  our clouds light themselves by it (by the code; until a mend in 0.2.2 that light was put at the wrong longitude,
  and the mend has not been looked at: next but one). On film, before that mend,
  a flash to the ground lights the ground brightly and flatly while the sky over it stays black. A flash to the
  ground seen from under the cloud's base is drawn after our
  clouds, from the ground to the base only (the clouds are laid on after everything see-through, and drew over
  it wherever there was cloud behind it); from above the base it is drawn before them, and a cloud in front hides
  it. A cloud lower than the base where the flash is, between it and the camera, does not.
* **The space centre's weather is the same for everyone at the same moment**: it is worked out from the clock.
  So the same launch at the same time always meets the same weather (good for trying again), and a forecast is
  exact for this weather, not a guess; the forecast's "chance of no go" comes from the weather a little earlier,
  later and to either side.
* **A city's weather is laid over the space centre's region of Kerbin only** (in full within 500 km, gone by
  800), and it is the city's weather now, whatever the game's clock says. It is fetched while the game runs and
  a city is typed in; without a network the last weather fetched is kept.
* **Made and looked at on a Mac; tried on Windows** (2026-10-10, Direct3D 11, with HarmonyKSP): the clouds, rain,
  fog, snow and a storm held at the launch pad, and the clouds on OpenGL too (see [Clouds](Clouds)); then its
  sounds (recorded where the game's sound leaves it and measured, not listened to), lightning at night, a real
  city's weather, the wind carrying a craft in flight, and Duna's dust storm (see
  [What was tested](What-was-tested)); on 2026-10-18 the mods as they stood that morning, three skies over the pad
  alike on Direct3D 11 and OpenGL. Then 0.5.0 on 2026-10-20 and 21, with Scatterer and EVE (fair, cloudy and
  stormy skies, the shadows, lying snow, the drops on the glass, towering heaps, a thin layer from inside it), and the lumpier
  heaps with less grain on 2026-10-24, beside Deferred, FAR and KSP Community Fixes too. 0.6.0's weather centre, Doppler and
  sonic booms have run on the Mac only so far.
  Not run on Linux.
* **A held "Windy" day** brings the wind aloft down to the ground and makes the day's wind 2.6 times as strong; on a
  calm day that is still not much (2.8 m/s at 10 m at the pad on Windows, with 5 m/s at a kilometre).
* **Eve's virga and Jool's lightning deep in its bands** are in the weather's numbers but not drawn yet. (Duna's dust
  devils are drawn since 0.5.0, by Volumetric Explosions 0.8.0 or later; without it there are none.)
* **Jool has no clouds of the mod's own** (since 0.2.2), nor any world with no ground under its air: it keeps the look
  the game and EVE give it. Its weather is its winds (in bands), its rough air and its lightning, which there is all
  within the cloud: the scene flashes, no channel is drawn. (Until 0.2.2 the weather's deck was drawn there as a flat
  grey disc under the craft: see [Clouds](Clouds).)
* **The clouds did not sit on the planet** (found in 0.2.2, there since the clouds were made; mended by the code,
  the mend **not yet looked at in the game**): they were laid out in the scene's axes, which stand turned against the
  planet by an angle that is different after every load. So the sky over a craft was the weather of another longitude
  on the same latitude, not the weather its rain and wind come from; storms' towers and the light of flashes within
  cloud were placed that angle away; and from orbit the clouds did not turn with the planet. With the weather held it
  did not show. See [Clouds](Clouds), "0.2.2".
* **Duna's nearest ground in a dust storm is near black**: the ground there is nearly as dark on a clear day (it
  takes next to no light from Duna's sky), and the storm's veil needs a hundred metres to cover anything. Dust blown
  along the ground, for Natural Light's veil, is written and was looked at in the game (on the branch
  `sky-ground-dust`): the ground from a few metres out comes dim red-brown, the ground at the camera's feet stays
  dark, and a craft thirty metres off is nearly hidden; not put in. See [What was tested](What-was-tested).
* **Far heaps of cloud are fainter than near ones**: beyond ten or twenty kilometres the walk's long steps through clear
  air step over a small heap in most frames. And **the clouds' "lower" setting** draws as far and as tall as the middle
  one (since 0.2.2; before, it drew no storm towers), more coarsely and in a smaller picture.
* **On a world much larger than the game's own** (a planet pack's, more than about 1,400 km in radius) the clouds' map
  is still asked of the weather place by place: seconds of a thread at the start of each flight, with no clouds until
  it is done. Kerbin's takes a third of a second.
* **Scatterer's sun flare goes behind these clouds** (since 0.5.0: they hand Scatterer how much of the sun shows through
  them, where it is in the picture, which every pass of its flare is dimmed by), but on OpenGL not behind a cloud within
  the near camera's 400 m, and on Direct3D it has not been looked at (whether the flare is dimmed by the cloud on the sun
  and not by one mirrored top to bottom). Without Scatterer there is no flare to hide.
* **EVE's clouds are hidden where these are drawn** (as installed): its flat layer, its puffs (found by their holder's
  name every frame and made inactive whole, since 0.5.0) and its cloud shadows, from the first frame on a world. EVE's
  city lights stay. Hiding them is a setting: with it off EVE's are drawn as well as these, two skies of cloud; with
  these clouds off, EVE's alone, as without this mod.
* **Under Blackrack's clouds** (these switched off) the weather goes by his only near the camera, within 12 km. Farther
  off it is the weather's own: a forecast, the launch window's look round, and the weather centre's map do not see his
  clouds. On Duna his dust storms are left his, and the weather's own dust is drawn as well. Tried on Kerbin only
  (Direct3D 11, 2026-11-03); Laythe, Duna, and Natural Light under his clouds not yet.
