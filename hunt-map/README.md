# Huntsville Hunt Map

A personal hunting map for public land around Huntsville, Alabama. It covers deer and waterfowl, with real public-land boundaries, county lot lines, wood duck habitat and a daily **Hunt Score** that ranks spots from the live forecast, season dates and your own weights.

It runs as a single web page served by a small nginx container. All map data loads live from public government GIS servers. There's no account, no backend and no database: your settings stay in your own browser.

---

## Quick start

You need Docker (Docker Desktop on Mac or Windows, or Docker Engine on Linux).

```bash
# from this folder
docker compose up -d --build
```

Open **http://localhost:8082** in your browser.

Stop it with:

```bash
docker compose down
```

Without Compose:

```bash
docker build -t huntsville-hunt-map .
docker run -d --name hunt-map -p 8082:8080 --restart unless-stopped huntsville-hunt-map
```

Without Docker at all, open `site/index.html` directly in a browser. Everything works except possibly "Show my location". Some browsers only allow location on `localhost` or HTTPS, which the container gives you.

### Using it on your phone

Open **https://rossmeadow.github.io/hunt-map/** on your phone. It's the same page served over HTTPS by GitHub Pages, so **Track my location** works anywhere you have a cell signal. Every push to `main` that changes `site/` republishes it automatically (`.github/workflows/pages.yml`). Your stars, logs and spots stay in each browser, so the phone and the computer keep separate copies; use the hunt log's Export and Import to move them.

The Docker container serves plain HTTP. Phone browsers won't share GPS location with it over your home network, so use the HTTPS address on your phone.

Inside the container nginx listens on port 8080; Compose publishes it on port **8082** on your computer (change `"8082:8080"` in `docker-compose.yml` to use another port). The health check is at `/healthz`.

---

## What's on the map

### Left panel: layers

| Toggle | What it shows | Source |
|---|---|---|
| Base map | Satellite, USGS Topo or OpenStreetMap streets | Esri World Imagery, USGS The National Map, OpenStreetMap |
| Public land (PAD-US) | **Bright green:** state land and WMAs. **Bright blue:** TVA land. Thinner blue: other federal land (refuge, Army). Thin gray: other public land. Tap for manager, access and acreage. | USGS Protected Areas Database, `Fee_Manager` layer |
| Private lot lines | County tax-parcel lines, shown at about 1:10,000 zoom and closer. Tap for owner, parcel ID and acreage. | County GIS servers (see *Data sources*) |
| Redstone Arsenal (always on) | Red shaded area labeled **Redstone Arsenal - No Hunting**, using the official PAD-US boundary. If that doesn't load, an approximate dashed outline is drawn instead. | USGS PAD-US |
| Hunt-plan spots | Deer areas with season notes and a forecast link | Compiled from 2026–27 ADCNR and USFWS rules |
| Public wood duck spots | Ranked waterfowl spots (teal), closed refuges (gray rings) | Compiled from 2026–27 ADCNR rules |
| Only boat-access spots | Only spots reached by water, plus closed refuges to avoid | Same |
| Guntersville shallows | Water 8 ft deep or less: submerged weed beds (teal), emergent marsh and flats (gold), other shallows (light blue). Shown at zoom 11 and closer. | USFWS National Wetlands Inventory, lacustrine littoral class |
| Probable duck spots | Up to 15 numbered pink diamonds on Lake Guntersville, best first | Computed in the browser from NWI shallows and timber |
| Wooded wetlands | Forested and shrub swamp: flooded timber, buttonbush, beaver ponds. Shown at zoom 11 and closer. | USFWS National Wetlands Inventory |
| Charted depth: 9 ft line | **Dark blue:** 9 ft or deeper, mostly the old river channel. **Light blue:** charted water under 9 ft. Unshaded creek arms weren't charted. Tap for the depth range and survey year. Shown at zoom 9 and closer; turning it on jumps to Guntersville. | USACE Inland Electronic Navigational Charts, `DEPTH_AREA` |
| Acorn-bearing oak forest | **Amber:** oak-dominated upland (most acorns). **Coral:** oak mixed with pine or sweetgum. **Purple:** bottomland hardwoods with water, willow and cherrybark oak. Forest stands at 30 m, not single trees. Tap for the forest type. | LANDFIRE 2025 Existing Vegetation Type |

Other controls: **Jump to** any spot, and **Track my location** for live GPS.

**Track my location** follows you with a blue dot and an accuracy circle until you tap **Stop tracking**. The first fix zooms to you; after that the map stays where you put it, and **Center on me** brings you back. While your position is fresh (up to 6 hours, saved in `hs-me`), the Hunt Score measures distance from you instead of from home, and the list re-ranks after you've moved about a tenth of a mile. Phones only share location over HTTPS or on localhost (see *Using it on your phone*).

### Right panel: Hunt Score

1. Pick a game: **Deer (gun or primitive)**, **Deer (bow)** or **Waterfowl**.
2. Pick a day: today plus the next 6 days.
3. Every spot gets a score from 0 to 100. The list is ranked and the map markers are colored to match:
   - 75 and up: orange (prime)
   - 60–74: amber
   - 45–59: olive
   - Below 45: gray-green
   - Closed: dashed gray
4. Tap a spot for its factor breakdown, that morning's forecast, a wind setup tip and your star rating.

Options:
- **I have a boat.** Boat-only spots get a pressure bonus. Unchecked, they're capped at 10.
- **This fall's acorn crop** (Poor to Bumper, default Average) scales the acorn part of the habitat score. Set it from what you see while scouting.
- **Color the map by score** turns the score markers on or off.
- **Weights for this game** has a slider per factor, saved separately for each game.
- **Rank by** reorders the list (saved in `hs-sort`):
  - **Hunt score**: best score first (the default).
  - **Closest to me**: straight-line distance from your GPS position, or from home if location is off.
  - **Easiest to reach**: the spot's "getting there" rating, then distance.
  - **Quickest trip**: rough door-to-stand time: road miles at about 1.3× straight-line and 45 mph, plus 5, 15, 30, 50 or 75 minutes for access ratings 1–5.

  Closed spots always sort last, and so do boat-only spots when **I have a boat** is off.

**Getting there** ratings (1 = drive right up, 5 = open-water boat run or a long, rough hike) are my estimates from each area's terrain and access, with the reason shown in the spot's breakdown along with a Directions link. Change them with the `a` and `aWhy` fields in `DEER` and `DUCK`; your own spots have a **Getting there** setting in the add-spot form.

---

## My spots: add your own

Click **+ Add a spot** in the Hunt Score panel and then click the map. You can also right-click on desktop or long-press on a phone.

1. **Land check.** The app looks up the point in PAD-US and tells you whether it's on public land and who manages it, warns you if it's on Redstone Arsenal, or says no public land was found (possibly private or open water).
2. **Fill in the details:** a name, the game (deer, waterfowl or both), habitat and pressure ratings (1–5), whether it's boat access only, and which **season rules** apply. The options are the nearest known area (the default), state seasons for TVA or other public land, or any specific area.
3. **Save and score.** The spot gets its own live forecast and joins the Hunt Score rankings, the deer vs ducks comparison, the hourly forecast chart, the hunt log and the Jump to list (under *My spots*). It shows on the map as a purple pin. Tap the pin for today's scores and an **Edit** button, which also lets you delete it.

Spots are saved in the browser (`hs-custom`).

## How the Hunt Score works

```
score = Σ(factor × weight) / Σ(weights)
        × 0.75 if partly open   × 0.85 if dates need verifying
        = Closed (no score) if the season is shut that day
```

### 1. Season check

Before scoring, each spot is checked against its 2026–27 season dates for the chosen game.

- **Closed** means no score. Examples: no gun hunt that day, Sunday at Wheeler NWR, outside duck season.
- **Partial (×0.75):** the Mud Creek and Raccoon Creek dewatering units are closed to waterfowl on Tue–Thu until the last 14 days of the season. The rest of each WMA stays open.
- **Verify (×0.85):** dates I couldn't confirm. This covers Feb 6 (youth and veteran/military waterfowl day only).

### 2. Factors (each 0–100)

| Factor | Deer | Waterfowl |
|---|---|---|
| **Weather** | 35% cold (degrees below normal high × 4), 25% front (pressure rise from yesterday 7 AM), 20% wind (calm best, over 20 mph worst), 20% rain (dry best) | 30% cold (× 3.5, +10 for a N/NW wind), 25% wind (8–18 mph best), 20% sky (light rain or overcast best, bluebird lower), 25% front (day after a front best) |
| **Timing** | Rut: Dec 18 – Jan 10 = 100, Dec 10–17 and Jan 11–20 = 75, otherwise 45 | **Migration** (see below): 30 + 70 × where the day falls on the typical Wheeler NWR duck curve, scaled by how this season compares with normal, plus a northern cold push |
| **Pressure** | Base rating 1–5 (5 = fewest hunters) → 20–100. −15 on weekends, −18 on holidays, −8 on school-break weekdays (halved for boat-only spots). +15 for boat-only spots if you have a boat. Blended with your hunt-log reports (see below). | Same |
| **Habitat** | Base rating 1–5 → 20–100, blended 50/50 with **acorns** (see below) | Base rating, blended 70/30 with **acorns** |
| **Distance** | Straight-line miles from Huntsville: 25 mi or less = 100, sliding to 15 at 150 mi | Same |
| **My rating** | Your stars 0–5 → 0–100 (default 3) | Same |

Normal highs used for "cold": Dec 55°F, Jan 52°F, Feb 56°F (NWS Huntsville averages).

### Acorns

Acorns are the main fall and winter food for deer and wood ducks, so the habitat factor looks at how much oak forest is near each spot and whether its acorns are on the ground right now.

1. **Oak near the spot.** The app samples the LANDFIRE 2025 vegetation map every 250 m within 2 miles of the marker and counts the share that is oak-dominated upland, mixed oak, or bottomland hardwood. This is fetched once per location and kept for good in the browser (`hs-oak`).
2. **What's on the ground today.** Each oak group follows its own season curve (the share of the year's acorns down and not yet eaten):
   - **White and chestnut oak:** drop from mid-September, peak through early November, mostly eaten or sprouted by mid-December.
   - **Red, black and southern red oak:** drop through October, peak into mid-December, then thin to about a third by early February.
   - **Bottomland oaks (water, willow, cherrybark):** drop from mid-October, peak through December, about half left in February.
3. **Score.**
   - **Deer:** upland oak counts fully, mixed oak at 60%, bottomland at 80%. About half the area in productive oak scores 100.
   - **Ducks:** only bottomland oak counts fully (upland oak at 10%), because wood ducks feed on the small bottomland acorns. About 15% bottomland scores 100. A green-tree reservoir (Mud Creek's Wannville unit) counts as at least 15% bottomland, since the vegetation map can't see flooded oak.
   - The result is multiplied by your **acorn crop** setting: Poor ×0.4, Below average ×0.7, Average ×1, Good ×1.15, Bumper ×1.3.
   - **Fresh drop:** until about New Year's, if the spot had winds of 18 mph or more, or half an inch of rain, that day or the day before, it gets +8 for newly knocked-down acorns.
4. **Blend.** Deer habitat = 50% your rating + 50% acorns. Duck habitat = 70% your rating + 30% acorns, since water level and cover matter more for ducks.

The spot's breakdown shows the oak share, the stage of the drop (for example, "red oak acorns at peak; white oak acorns mostly gone") and any fresh-drop bonus. Until the oak map loads for a spot, habitat is your rating alone.

The curves are typical north Alabama timing, not measured drops. Crops vary a lot year to year and tree to tree, so scout.

### 3. Default weights

| Factor | Deer (gun and bow) | Waterfowl |
|---|---|---|
| Weather | 30 | 30 |
| Timing / Migration | 20 | 20 |
| Pressure | 20 | 20 |
| Habitat | 15 | 15 |
| Distance | 10 | 5 |
| My rating | 5 | 10 |

### Busy days

| Day type | Pressure penalty | Dates |
|---|---|---|
| Holiday | −18 | Thanksgiving Thu–Sun, Dec 24–26, Dec 31, Jan 1, MLK Day, Presidents' Day |
| Weekend | −15 | Every Saturday and Sunday |
| School break | −8 | Weekdays from Dec 19 to Jan 4 |

Boat-only spots take half the penalty. Day chips are marked "hol" for holidays and "brk" for school-break days.

### Hunt log: your own pressure data

Under **My hunt log** in the Hunt Score panel, or **+ Log a hunt here** on any spot, record what you saw after each hunt: trucks at the gate or ramp, boats, other hunters, shots heard, game seen and harvested, and notes.

- **Crowding for a trip:** trucks × 6 + boats × 10 + hunters × 12 + shots (none 0, a few 15, lots 35), capped at 100. The observed pressure score is 100 minus crowding.
- **Blending:** with *n* logs for a spot and game, the pressure factor = estimate × (1 − k) + your average × k, where k = n / (n + 2). That's about 33% yours after 1 log, 67% after 4, 80% after 8.
- **Day matching:** weekend and holiday logs are used for scoring weekends and holidays, and weekday logs for weekdays. Other day types are used only when there's no match.
- The spot's breakdown also shows your average game seen per trip.
- The log is stored in the browser (`hs-log`). **Export** saves a JSON backup, and **Import** merges one in, for example on another device.

### Waterfowl migration factor

This is built from Wheeler NWR's ground counts of total ducks (USFWS), the best long-running duck count in north Alabama.

| Season | Counts used |
|---|---|
| 2024–25 | Nov 5: 11,112 · Dec 3: 26,329 · Dec 17: 17,046 · Dec 31: 23,978 · **Jan 14: 42,548** · Jan 28: 30,806 · Feb 25: 7,938 |
| 2025–26 | Nov 18: 5,001 · Nov 25: 12,324 · Dec 9: 14,293 · Dec 23: 21,855 · **Jan 6: 38,062** · Jan 20: 25,126 · Feb 17: 11,237 |
| 2026–27 | Nov 24: 7,386 (latest in the app; update it under *Waterfowl migration data*) |

1. **Typical curve:** the two seasons are interpolated by date and averaged. The app expresses each day as a fraction of the peak. Both seasons peaked in early-to-mid January.
2. **This season vs normal:** the latest count divided by the curve's value on that date, limited to 0.4–1.6. The effect fades over 45 days after the count date, because birds catch up and the data goes stale. Enter newer counts to keep it current.
3. **Northern push:** a daily forecast for Springfield, IL (Open-Meteo). A low of 15°F or colder in the last 3 days adds +15, 25°F or colder adds +8, and an inch or more of snow adds +5. Freeze-ups up the flyway push ducks south.

Wood ducks are largely local birds in Alabama, so migration matters less for them than for mallards, gadwall and teal. Lower the Migration weight if you're hunting only woodies in timber.

### Deer or ducks?

The top of the Hunt Score panel compares the **best open deer spot** (gun or bow, whichever scores higher) with the **best open duck spot** for the selected day, plus a 7-day strip marked Deer, Duck or Even (within 5 points). Each side uses its own weights, so the comparison reflects how you've tuned each game.

### Morning or evening? (solunar and game forecast)

Every open spot shows **best: morning / evening / either**, and its breakdown shows a *Best time* box. It combines:

1. **Solunar periods.** These are the same moon-based "fish and game" tables printed in outdoor magazines, calculated in the app for each spot and day.
   - **Majors** are when the moon is directly overhead or underfoot. A major inside the morning window (1 hour before to 2½ hours after sunrise) or the evening window (2½ hours before to 30 minutes after sunset) adds +20.
   - **Minors** are moonrise and moonset, and add +10.
   - Days within about 3 days of a new or full moon are flagged as strong solunar days.
   - For ducks, solunar effects count half, because duck flights follow light and weather more than the moon.
2. **Weather in each window.** Calm wind helps deer (8–18 mph helps ducks), rain hurts deer, and a cold start (well below normal) favors morning. Pressure falling through the day, meaning a front arriving, favors evening because animals feed ahead of it. Pressure rising all day, or an unusually warm day, also leans evening for deer.
3. **Species habits.** Ducks start with a morning bias (68 vs 42) because they fly hardest at first light. Deer start even (50 vs 50).

If the two windows score within 6 points, it says **Either**. The box also lists legal shooting hours (deer: 30 minutes before sunrise to 30 minutes after sunset; ducks: 30 minutes before sunrise to sunset), sunrise and sunset, moon phase, and the major and minor times. The deer vs ducks box notes the best time for each top spot.

Evidence that moon timing drives deer movement is mixed, so the weather and species parts carry about as much weight as the solunar part. Sun and moon math uses the bundled SunCalc library (`site/vendor/suncalc.js`).

### Hunting & fishing forecast chart

Under the deer vs ducks box there are two vertical bar charts for the spot you have open (or the top-ranked spot if none is open):

- **Hourly activity, midnight to 11 PM.** Each bar is 0–100.
  - Solunar majors add +55 within an hour (+20 within 2 hours). Minors add +30 within 30 minutes (+10 within 75 minutes).
  - Sunrise and sunset add +25 within an hour (+10 within 2 hours).
  - Days near a new or full moon are ×1.15, and quarter moons ×0.9.
  - Hours with wind over 15 mph are ×0.7, and rain ×0.75.
  - Colors: orange for majors, amber for minors, green for other hours. Faded bars are outside legal shooting hours, and a red line marks the current time today.
- **7-day outlook.** A day rating from the moon phase (strongest at new or full) plus majors and minors falling within 90 minutes of sunrise or sunset, labeled Excellent, Good, Fair or Poor.

The solunar periods are the same ones fishing tables use, so the chart doubles as a fishing forecast.

### 4. Wind setup tip

This uses the forecast wind direction at 7 AM.
- **Deer:** sit on the downwind side of the trail or bedding you're watching, and walk in from that side.
- **Ducks:** put the wind at your back, so birds finish into the wind in front of you.

### Forecast

The page calls the free [Open-Meteo](https://open-meteo.com) forecast API on load, with every spot in a single request: hourly temperature, pressure, wind, rain and cloud cover. Your own spots share one more request. Each spot's forecast is kept in the browser for an hour (`hs-wxc`), so reloading within the hour doesn't refetch it. For each day it uses the high and low, the average wind at dawn (5–9 AM) and dusk (3–6 PM), the 7 AM wind direction, daytime rain, and the pressure change from the previous 7 AM. If the forecast doesn't load, weather counts as a neutral 50.

---

## Lake Guntersville depth and duck spots

No free, public depth-contour survey exists for Guntersville. TVA's bathymetry isn't published, and detailed contours are in paid apps like Navionics and i-Boating. The app uses two public sources instead.

**Charted depth: 9 ft line.** The Army Corps' Tennessee River navigation charts (2007 surveys) mark only one depth line on Guntersville, at 9 ft. The layer shades charted water 9 ft or deeper in dark blue and under 9 ft in light blue. Upper creek arms weren't charted and stay unshaded. Depths are at the chart's pool level, and the lake runs about 2 ft lower in winter. The same charts cover Wheeler and Pickwick.

**Shallows: National Wetlands Inventory depth classes.**

- **Littoral (`L2…`)** is lake water 8 ft deep or less at low water. That's where puddle ducks feed and where you can set decoys.
- `L2AB` marks submerged weed beds: hydrilla, milfoil and pondweed. Gadwall, wigeon and divers key on these.
- `L2EM` marks emergent marsh, and `L2US` exposed flats and shallow shore.
- **Limnetic (`L1…`)** is deeper than 8 ft, so it isn't shaded.

**How probable spots are picked** (when you turn on *Probable duck spots*):

1. The app pulls every shallow weed bed (`L2AB`) and emergent marsh (`L2EM`) polygon on the lake from NWI, plus forested and shrub swamp (`PFO`, `PSS`).
2. Each polygon gets a score: size (√acres × 6, capped at 40), +12 for a weed bed, +10 for marsh, and +25 if timber or shrub swamp is within about 1,300 ft (+12 within about 3,300 ft). Timber nearby favors wood ducks.
3. It drops polygons under 1 acre and anything inside the North Sauty or Crow Creek refuges (approximate circles).
4. It keeps the best spot per ~2,000 ft so markers don't stack, and shows the top 15.

The marked spots are scouting leads, not guarantees. Check that the shoreline isn't posted or developed, stay clear of houses and docks, and check TVA's current Guntersville lake level, since winter pool changes what's huntable and runnable.

## Spots and season dates (2026–27)

Checked against Alabama Rule 220-2-.56 (*2026–2027 Wildlife Management Area Hunting Seasons*), Rule 220-2-.164 (Crow, Mud and Raccoon Creek waterfowl), the 2026–27 Alabama waterfowl guide and the 2026–27 Wheeler NWR hunt permit on Dec 12, 2026. Only dates from today through the end of the season are listed.

### Deer

| Spot | Bow | Gun / primitive | Notes |
|---|---|---|---|
| Wheeler NWR | Oct 15 – Feb 10 | Flintlock Jan 4–16 (bucks only) | Mon–Sat only. Refuge permit. Take stands out daily. |
| Skyline WMA | Oct 15 – Feb 10 | Dec 10–13, 17–20, 24–27, Dec 31 – Jan 3, Jan 7–10, 21–24 | Gun days bucks only, 3 points on one side |
| Coon Gulf Tract | Oct 15 – Feb 10 | Jan 14–17, Jan 28–31 | Either sex |
| Crow Creek / Mud Creek | Jan 2–10 | — | Archery only |
| Little River WMA | Oct 15 – Feb 10 | Gun Dec 10–13, 24–27, Jan 7–10; primitive Dec 14–18 | Gun days bucks only (3 points on one side); primitive 1 deer a day with buck restrictions; no duck hunting on deer gun days |
| Lauderdale WMA | Oct 15 – Feb 10 | Dec 10–13, 24–27; Zone A Dec 31 – Jan 3; Zone B Dec 17–20, Jan 7–10 | Either sex |
| Freedom Hills WMA | Oct 15 – Feb 10 | Dec 10–13, 24–27, Jan 21–24; Zone A Jan 7–10, 28–31; Zone B Jan 14–17, Feb 4–7 | Either sex |
| Riverton CHA | Oct 15 – Feb 10 | Dec 12–20, Jan 9–17, Jan 23–31, plus every Wed and Sat | |
| Black Warrior WMA | Oct 15 – Jan 27 | Dec 10–13 (Zone A), Dec 17–20 (Zone B) | Bucks only, 4 points on one side |
| TVA: Guntersville Dam north | Oct 15 – Feb 10 (either sex) | Nov 21 – Feb 10: bucks only except **either sex Dec 12 – Jan 1** (Zone C) or **Jan 3** (Zone A) | State season for open permit-public land. No baiting on TVA land. Hunter orange during gun season. No hunting on the dam reservation. |

### Waterfowl

The season runs Dec 5 – Jan 31, plus Feb 6 for youth and veteran/military hunters. The daily limit is 6 ducks, no more than 3 of them wood ducks. You need a federal duck stamp, a state duck stamp, HIP registration and nontoxic shot.

| Rank | Spot | Access | Notes |
|---|---|---|---|
| 1 | Mud Creek WMA (Wannville unit, Green Tree Reservoir) | Road / boat | Flooded oak timber. Dewatering unit closed Tue–Thu until Jan 18. 25-shell limit. No launching before 3 AM. |
| 2 | Raccoon Creek WMA | Road / boat | Same Tue–Thu closure. No air-cooled motors in the dewatering unit north of Hwy 117. |
| 3 | Seven Mile Island WMA | **Boat only** | Islands on Pickwick Lake. Key Cave NWR section closed. |
| 4 | Crow Creek WMA | Road / boat | Open daily. Stay off Crow Creek Refuge. |
| 5 | Swan Creek WMA | Road / boat | Dewatering unit by drawing. Rest open daily. |
| 6 | Mallard-Fox Creek WMA | **Boat** | Creek mouths and wooded backwaters |
| 7 | TVA: Guntersville creek arms (Jackson) | **Boat** | State rules unless posted. Avoid North Sauty Refuge. |
| 8 | TVA: Guntersville creek arms (Marshall) | **Boat** | Backwater pockets near beaver-pond creeks |
| — | Wheeler NWR, North Sauty Refuge, Crow Creek Refuge | — | **Closed to waterfowl hunting** |

### What wood duck habitat looks like

Use the wetlands layer and satellite view to find:
- Flooded hardwood bottoms and green-tree reservoirs with oaks dropping acorns. Acorns are their main winter food.
- Beaver ponds, especially small, timbered ones up creek drainages. On the wetlands layer, a `b` in the wetland code means beaver-made water.
- Buttonbush, willow and swamp privet thickets mixed with open water.
- Oak-lined creek arms and sloughs off the main lake, out of the wind, often with duckweed and standing dead timber.

The best spots are where shaded wetland overlaps a public-land boundary, especially off a creek arm you can only reach by boat.

---


## Seven Mile Island: 1448 jon boat plan

Turn on **Seven Mile Island: 1448 jon boat plan** to load everything from official data and zoom to the area.
- **Boundaries:** the official ADCNR outlines of Seven Mile Island WMA (dashed green) and Key Cave NWR (red, closed to waterfowl).
- **Flooded timber (green):** forested and shrub wetlands from the National Wetlands Inventory. Only areas whose interior point falls inside the WMA and outside Key Cave are kept.
- **Shallow flats (tan):** lake littoral shore that can turn to mud at winter pool (408 ft, versus 414 ft in summer).
- **Open main channel (red tint):** deep open water where rollers build in wind. Avoid it in a 14 ft boat when it's rough.

If any of that data fails to load, nothing is drawn. The app never shows a guessed outline.

## Boat ramps: duck traffic

Turn on **Boat ramps: duck traffic** to see every ADCNR ramp on Guntersville, Wheeler, Pickwick and Wilson. The ramp locations load live from the official ADCNR `DCNRBoatRamps` service. The two Swan Creek WMA launches come from ADCNR's Swan Creek hunt map.

Colors show duck traffic, checked December 2026:
- **Red (heavy):** Mud Creek, Crow Creek, Raccoon Creek, Swan Creek launches
- **Orange (moderate–heavy):** Waterfront, Mink Creek, Scottsboro City Park, Cotaco Creek
- **Yellow (moderate):** Wheeler ramps on the Elk River and Flint Creek arms, plus Triana and Arrowhead
- **Green (light):** lower Guntersville bass ramps, Pickwick, Wilson
- **Gray:** no duck reports found

The ratings are judgment calls from forum posts, reviews and regulations. Nobody publishes hunter counts by ramp. To change a rating, edit `RAMP_INFO` in `index.html`.

Seibold and Goose Pond aren't ADCNR ramps, and no official coordinates were found for them, so they aren't on the map. Add them as custom spots if you like.

## Where the spot markers come from

Nothing on the map is placed by estimate. Each marker sits on an official point you would actually drive or launch from, and every closed area is drawn from its official boundary.

| Spot | Marker | Source |
|---|---|---|
| Skyline WMA | 34.8641, −86.1019 | ADCNR check station |
| Crow Creek / Mud Creek (deer) | 34.8389, −85.8320 | ADCNR Jackson County Waterfowl Areas check station |
| Lauderdale WMA | 34.9155, −88.0586 | ADCNR check station |
| Freedom Hills WMA | 34.6350, −87.9977 | ADCNR check station |
| Riverton CHA | 34.8536, −88.0829 | ADCNR check station |
| Black Warrior WMA | 34.3323, −87.3529 | ADCNR check station |
| Swan Creek WMA | 34.6547, −86.9811 | ADCNR dewatering unit main launch |
| Mud Creek WMA (ducks) | 34.7547, −85.9006 | ADCNR Mud Creek boat ramp |
| Raccoon Creek WMA | 34.7519, −85.8364 | ADCNR Raccoon Creek boat ramp |
| Crow Creek WMA (ducks) | 34.8400, −85.8317 | ADCNR Crow Creek boat ramp |
| TVA Guntersville (Scottsboro) | 34.6328, −85.9719 | ADCNR B.B. Comer Bridge boat ramp |
| TVA Guntersville (Guntersville) | 34.4070, −86.1807 | ADCNR Town Creek boat ramp |
| Seven Mile Island WMA | 34.7473, −87.7459 | USGS GNIS official point |
| Coon Gulf Tract | 34.7642, −85.8289 | Forever Wild parking area |
| Wheeler NWR | 34.5480, −86.9505 | USFWS visitor center |
| Little River WMA | inside the official boundary | Computed when the app loads from the ADCNR WMA boundary |
| Mallard-Fox Creek WMA | inside the official boundary | Computed when the app loads from the ADCNR WMA boundary |

**Boundaries:**
- **Official WMA boundaries** layer (on by default): the ADCNR service `conservationgis.alabama.gov/adcnrweb/rest/services/WildlifeManagementAreas/MapServer/0`. State waterfowl refuges (North Sauty, Crow Creek, Key Cave NWR) are shaded red.
- **Wheeler NWR** is shaded red from its PAD-US refuge parcels whenever a duck layer is on. The whole refuge is closed to waterfowl hunting.
- **Guntersville probable duck spots** are excluded using the real North Sauty and Crow Creek refuge polygons, not circles. If those boundaries don't load, no spots are drawn.
- **Redstone Arsenal** comes only from its PAD-US boundary. If that boundary doesn't load, the app shows a warning instead of a guessed outline.

**Removed:** the fixed "TVA: Guntersville Dam north" deer marker. It was an estimate, and TVA land there is a patchwork of shoreline tracts. To score a TVA deer spot, turn on the TVA layer, click inside a TVA parcel and add it as a custom spot with **State season** rules. The app checks the point against PAD-US before scoring it.

## Data sources

| Layer | Endpoint |
|---|---|
| Official WMA and refuge boundaries | `https://conservationgis.alabama.gov/adcnrweb/rest/services/WildlifeManagementAreas/MapServer/0` (ADCNR) |
| Check stations and boat ramps | ADCNR `CheckingStations` and `DCNRBoatRamps` MapServers (values copied into the app) |
| Public land | `https://services.arcgis.com/v01gqwM5QqNysAAi/ArcGIS/rest/services/Fee_Manager/FeatureServer/0` (USGS PAD-US) |
| Wetlands | `https://fwspublicservices.wim.usgs.gov/wetlandsmapservice/rest/services/Wetlands/MapServer` (USFWS NWI) |
| Charted depth | `https://services7.arcgis.com/n1YM8pTrFmm7L4hs/ArcGIS/rest/services/USACE_IENC_Master_Service/FeatureServer/96` (USACE IENC `DEPTH_AREA`) |
| Oak forest | `https://lfps.usgs.gov/arcgis/rest/services/Landfire_LF2025/LF2025_EVT_CONUS/ImageServer` (LANDFIRE 2025 EVT; type names from LANDFIRE's `LF2025_EVT.csv`) |
| Lot lines: Madison and Limestone | `https://maps.madisonal.gov/server/rest/services/Development_Dashboard_Base_MIL1/MapServer` |
| Lot lines: Jackson | `https://web3.kcsgis.com/kcsgis/rest/services/Jackson/Public_ISV_Jackson/MapServer` |
| Lot lines: Marshall | `https://al50portal.kcsgis.com/al50server/rest/services/Marshall_Public_ISV/MapServer` |
| Lot lines: Morgan | `https://web5.kcsgis.com/kcsgis/rest/services/Morgan/Public/MapServer` |
| Lot lines: Lauderdale | `https://web5.kcsgis.com/kcsgis/rest/services/Lauderdale/Public/MapServer` |
| Lot lines: Lawrence | `https://web6.kcsgis.com/kcsgis/rest/services/Lawrence/Lawrence_Public_ISV/MapServer` |
| Lot lines: Cherokee | `https://web3.kcsgis.com/kcsgis/rest/services/Cherokee/Public/MapServer` |
| Forecast | `https://api.open-meteo.com/v1/forecast` |
| Imagery / topo / streets | Esri World Imagery, USGS The National Map, OpenStreetMap tiles |

Leaflet 1.9.4 and Esri Leaflet 3.0.12 are bundled in `site/vendor/`, so the page doesn't depend on a CDN.

---

## Customizing

Everything lives in `site/index.html`. Search for these arrays near the bottom of the script:

- **`DEER`**: deer scoring spots. Each has a name `n`, a location `ll`, habitat `h` (1–5), pressure `p` (1–5, 5 = least crowded), and `bow`/`gun` date ranges as `"MM/DD-MM/DD"` strings or `"verify"`. Flags: `noSun`, `wedSat`.
- **`DUCK`**: waterfowl scoring spots. Same fields, plus `boat`, `dwu` (Tue–Thu dewatering-unit closure) and `quota`.
- **`DEFW`**: default weights per game.
- **`HOME`**: the point distances are measured from. Change it if you live outside Huntsville.
- **`SPOTS`** and **`DUCKS`**: the info markers on the left-panel layers.
- **`COUNTIES`**: parcel servers. Add a county with its MapServer URL and parcel layer ID.
- **`OAK`**: LANDFIRE vegetation codes counted as oak, each with its group (1 upland, 2 mixed, 3 bottomland). If you change it, bump `OAK_V` so cached oak shares are refetched.
- **`WHITE`**, **`RED`**, **`BOTTOM`**: the acorn season curves, as `[day, share]` pairs where day 0 is Oct 1.
- **`gtr: true`** on a `DUCK` spot marks a green-tree reservoir for the acorn score.

### Updating

`docker-compose.yml` mounts `./site` into the container, so the running map always serves whatever is in your `site/` folder:

1. Replace `site/index.html` (or any file in `site/`) with the new version.
2. Refresh the browser. Use Ctrl+Shift+R, or Cmd+Shift+R on a Mac, to skip the cache.

No rebuild or restart is needed. Rebuild only when `Dockerfile` or `nginx.conf` changes:

```bash
docker compose up -d --build
```

Your star ratings and weights are saved in the browser (`localStorage` keys `hs-w`, `hs-stars`, `hs-mode`, `hs-crop`, `hs-sort`, `hs-me` (your last GPS position), plus `hs-mig`, `hs-log` and `hs-custom`), along with an hour-long forecast cache (`hs-wxc`) and a permanent oak-share cache (`hs-oak`). Clear site data to reset them.

**Each season,** update the date ranges in `DEER` and `DUCK` and the timing windows in `factors()` from the new ADCNR WMA rule (220-2-.56), the waterfowl rule (220-2-.77) and the Wheeler NWR hunt permit.

---

## Security updates

The image builds on **`nginx/nginx-unprivileged:stable-alpine`**: the current NGINX stable branch, running as a non-root user, with `apk upgrade` applied at build time. Compose also runs it with a read-only filesystem, all Linux capabilities dropped and no privilege escalation. All the vulnerabilities a scanner reports come from the base image, so the fix is always to rebuild on a fresh base:

```bash
docker compose build --pull
docker compose up -d
```

Do this every month or so, or whenever Docker Scout flags critical or high issues. The site files themselves aren't affected.

## Limitations

- **Needs a connection.** The map and data load live. There's no offline mode.
- **Missing counties.** Colbert and DeKalb have no lot lines; use their county viewers. Freedom Hills, Riverton and part of Little River fall there.
- **Tax maps aren't surveys.** Posted boundaries and official WMA maps win.
- **Public isn't the same as open to hunting.** Being on PAD-US doesn't make land open. Always check the managing agency's rules.
- **The score is a guide, not a guarantee.** Habitat and pressure ratings start as estimates. Tune them with your star ratings and weights as you learn your spots.
- **Rules change.** Verify dates, zones and area rules in the Outdoor Alabama app before each hunt. Check in on WMAs, and report deer through Game Check within 48 hours.

---

## Project layout

```
hunt-map/
├── Dockerfile            # nginx/nginx-unprivileged:stable-alpine (non-root), serves site/ on 8080, health check at /healthz
├── docker-compose.yml    # one-command build and run, published on port 8082
├── nginx.conf            # gzip, caching, health check
├── .dockerignore
├── README.md             # this file
└── site/
    ├── index.html        # the whole app: map, layers, Hunt Score
    └── vendor/           # Leaflet 1.9.4, Esri Leaflet 3.0.12, SunCalc 1.9.0
```
