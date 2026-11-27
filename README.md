# 📻 ShackWall

A ham radio information display for the shack: space weather, band conditions,
satellite passes, POTA spots, PSKReporter, weather, APRS, aircraft and
ships, on any screen that can open a web page. That means an iPad, a TV you cast
to, or a Raspberry Pi plugged into a monitor.

> **Status: early.** The page layout, clocks, live space weather from NOAA, HF
> band conditions from HAMQSL, US weather with antenna warnings from the
> National Weather Service, amateur satellite passes, POTA spots, PSKReporter
> band activity, APRS, aircraft from your own ADS-B receiver and ships from
> aisstream.io all work.

## What it looks like

On a 1080p TV: the column on the left stays put, and the big panel takes
turns between the forecast, satellite passes, POTA spots, band activity, APRS,
aircraft, ships and space weather alerts.

![The forecast page: 48 hours of temperature, wind against the antenna limit, and rain and thunder chances](img/forecast.png)

*The forecast page on a 1080p TV*

| | |
|---|---|
| ![Satellite passes: a sky plot of the next three passes beside the next seven, with frequencies](img/satellites.png) | ![POTA spots on a map centred on the station, beside the newest spots](img/pota.png) |
| Satellite passes | POTA spots |
| ![Band activity: PSKReporter reports to and from the grid square on a world map with night shaded](img/band-activity.png) | ![APRS stations on a live map round the station, beside the newest ones heard](img/aprs.png) |
| Band activity from PSKReporter | APRS stations nearby |
| ![Aircraft from the station's own ADS-B receiver on a map, beside a list nearest first](img/aircraft.png) | ![Ships in New York Harbor from aisstream.io, named on a map framed on where they are](img/ships.png) |
| Aircraft from your own ADS-B receiver | Ships from aisstream.io |
| ![On an iPad the fixed panels move across the top](img/ipad.png) | ![On an iPad, a plane's card open and the arrows at the panel's edges that a touch brings up](img/ipad-touch.png) |
| On an iPad | On an iPad, with a plane picked and the edge arrows showing |

## Install

You need an always-on Linux machine on your network (a Raspberry Pi 4 or 5, or
any PC) with Python 3.10 or newer. The steps assume you clone into your home
directory as `~/ShackWall`.

1. Get the code:
   ```bash
   sudo apt install -y git python3-venv && cd ~ && git clone https://github.com/gonzalu/ShackWall.git
   ```
   On Ubuntu, if apt asks for a versioned package, install that instead, for
   example `python3.14-venv`.
2. Create its Python environment:
   ```bash
   cd ~/ShackWall && python3 -m venv .venv && .venv/bin/pip install -r backend/requirements.txt
   ```
3. Copy the example settings and fill in your callsign, grid and time zone:
   ```bash
   cd ~/ShackWall && cp shackwall.env.example shackwall.env && nano shackwall.env
   ```
   Fill in `CONTACT_EMAIL` too. It goes into the User-Agent of every request,
   so a data provider who sees a problem can write to you instead of blocking
   you, and the National Weather Service asks for it.
4. Try it by hand:
   ```bash
   cd ~/ShackWall && .venv/bin/uvicorn backend.main:app --host 0.0.0.0 --port 8092
   ```
   Open `http://<that machine's address>:8092/` on any screen on your network.
   The first minute fills in as each source answers. Press Ctrl+C to stop.
5. Run it at boot. This fills your user name into the service file, installs
   it and starts it:
   ```bash
   cd ~/ShackWall && sed "s#YOUR-USER#$USER#g" shackwall.service | sudo tee /etc/systemd/system/shackwall.service >/dev/null && sudo systemctl daemon-reload && sudo systemctl enable --now shackwall
   ```
   Check it is running:
   ```bash
   systemctl status shackwall --no-pager
   ```

On an iPad, open the page in Safari, tap Share, then **Add to Home Screen**. It
then opens full screen like an app.

### Keeping it up to date

```bash
cd ~/ShackWall && git pull && .venv/bin/pip install -r backend/requirements.txt && sudo systemctl restart shackwall
```

Screens that are already open reload themselves when the page files change.

## The layout

A column on the left always shows the numbers you check at a glance: space
weather, band conditions and local weather. The large panel on the right cycles
through one subject at a time every 20 seconds. On a squarer screen like an
iPad, the column moves across the top.

To change page yourself:

| On | Next page | Previous page |
|---|---|---|
| A touch screen | swipe left, or tap the panel's right edge | swipe right, or tap its left edge |
| A computer | click the panel's right edge, or right-click anywhere on it | click its left edge |
| A keyboard | → or Page Down | ← or Page Up |

The edges are the outer tenth of the panel on each side; arrows show there
while your finger or mouse is on it. Tapping or clicking a dot under the panel
jumps straight to that page. The page you choose stays up for its full 20
seconds before the rotation carries on from there.

### More about what's on a map

On the ships page, tap or click a ship for a card beside it: what kind of
ship it is and how long, its speed and heading or whether it's moored, where
its crew says it's going, how far it is from you, its call sign and MMSI, and
when it was last heard.

On the aircraft page, tap or click a plane, or its row in the list beside the
map: its flight, airline and type, its height, speed and heading, where it's
flying from and to, whether it's climbing or descending, how far it is from
you, its tail number, its squawk code (7500, 7600 and 7700 are named, since
those are the codes a pilot sets when something is wrong) and its ICAO
address. The row of the plane you picked is marked in the list.

On the APRS page, tap or click a station, or its row in the list: what kind of
station it is, its temperature and wind if it's a weather station or its speed
and heading if it's moving, what its comment says, who put it up if it's an
object, how far it is from you, its grid square, how many times it has moved
in the last hour, whether its packet reached APRS-IS by radio through an iGate
or straight over the internet, and when it was last heard.

On the band activity page, tap or click a dot for its grid square: how far
away and in which direction it is, how many reports there were, the bands
your square was heard on there and the stations that heard it, the bands
that square was heard on in yours and the stations heard, the modes, the best
signal report and when the last one came in.

On the POTA page, tap or click a spot on the map, or its row in the list: the
activator, the park and its reference, the frequency, mode and band, how far
away it is with the beam heading to turn your antenna to, its grid square,
what the spot's comment says, how many times it has been spotted and by whom
(a Reverse Beacon Network skimmer is named as one), and when the last spot
came in.

On the satellites page, tap or click a pass's track on the sky plot, or any
pass in the list: when it rises, peaks and sets, and in which direction; how
high it gets; where it is now if it's up; its voice and linear frequencies,
uplink and downlink, with inverting transponders marked; and how old the orbit
it was worked out from is. A pass picked from the list that isn't one of the
three on the plot is drawn there in white.

The card keeps up to date while it's open. Where several sit under your
finger, as at a busy pier, over an airport, round a city's digipeaters or
across Europe on the world map, the card lists the nearest six so you can pick
one, and says how many are there.

| | |
|---|---|
| ![A ship's card: Bohemia, a 138 m tug under way at 10 knots, with where it's going, how far away it is, its call sign, MMSI and when it was last heard](img/card-ships.png) | ![A tap on a busy pier lists the nearest six of the fifteen ships there](img/card-ships-list.png) |
| A ship | A busy pier: the nearest six of fifteen |
| ![A plane's card: a JetBlue A320 climbing out of JFK for Detroit, with its height, speed, heading, tail number, squawk and ICAO address](img/card-aircraft.png) | ![An APRS weather station's card: temperature, wind, distance, grid square and how its packet reached APRS-IS](img/card-aprs.png) |
| A plane | An APRS weather station |
| ![A grid square's card on the band activity map: 125 reports from EL98 in Florida, the bands each way, the stations heard, the modes and the best report](img/card-band-activity.png) | ![A POTA spot's card: KC5JEC in a New Mexico park on 40 m FT8, with the beam heading, grid, spot comment and the skimmer that spotted it](img/card-pota.png) |
| A grid square on the band activity map | A POTA spot |
| ![A satellite pass's card: the ISS, when it rises, peaks and sets and where, and its three voice frequencies](img/card-satellites.png) | |
| A satellite pass | |

While a card is open the pages stop cycling. Tap empty map, the card's ×, or
press Esc to close it; changing page closes it too. A card left alone closes
itself after 45 seconds, so a screen nobody is using goes back to cycling.

The HF bands panel shows N0NBH's Good / Fair / Poor call for each pair of
bands, by day and by night. The half of the day it is at your station is
bright and the other is dimmed; ShackWall works out where the sun is from
your position, so it switches at your own sunrise and sunset.

The weather panel shows the latest observation from the nearest reporting
station, the strongest gust and the highest chance of thunder forecast for the
next 24 hours, and what that means for your antennas:

- **Lower antennas** during a tornado, severe thunderstorm, extreme wind, high
  wind, hurricane or tropical storm warning, or when gusts reach
  `WIND_LOWER_MPH` (45 by default).
- **Watch antennas** during a matching watch or a wind advisory, when gusts of
  `WIND_WATCH_MPH` (30 by default) are forecast, or when the chance of thunder
  reaches 30%.
- **Antennas OK** otherwise.

Set the two wind limits in `shackwall.env` for what your antennas can take.

The large panel takes turns between these pages:

- **Forecast:** three 48-hour charts (temperature; wind and gusts against your
  `WIND_WATCH_MPH` line; chance of rain and of thunder), with nights shaded,
  the next four forecast periods underneath, and any active NWS alerts across
  the top.
- **Satellite passes:** a sky plot of the next three passes (the horizon is
  the rim, straight overhead the middle, north at the top) beside the next
  seven, each with its direction, length and frequencies. While a satellite
  is up, a ringed dot shows where it is.
- **POTA spots:** activators on the air now, newest first, on a map centred
  on your station beside the list. The map keeps true distance and direction
  from you, so the bearing to a park is the way you'd point a beam; rings mark
  every 1,000 miles. Activators who have signed off (QRT) are left out.
- **Band activity:** a world map of every PSKReporter report in the last 30
  minutes with a sender or a receiver in your 4-character grid square: blue
  where stations near you were heard, orange the stations heard near you.
  Night is shaded, and its soft edge is the gray line. Under the map, each
  band's counts and its farthest station. It shows where the bands are open
  from your area whether or not your own rig is on.
- **APRS:** every station heard within `APRS_RANGE_KM` (100 km by default) in
  the last hour, on a live map beside the newest ones. Mobiles are blue arrows
  pointing the way they are going, with a trail; weather stations are orange
  dots; objects such as repeaters and nets are green diamonds; digipeaters
  and iGates are grey squares. The map is OpenStreetMap from OpenFreeMap, as
  on FlightBoard's dashboard, fetched by the browser showing the page. Add
  `?map=static` to the page's address to keep a screen from fetching any map:
  the stations are then drawn on a plain background.
- **Aircraft:** what your own ADS-B receiver sees, on the same map, nearest
  first, with altitude (↑ climbing, ↓ descending) and, through FlightBoard,
  the route, airline and aircraft type. Set `AIRCRAFT_URL` to FlightBoard's
  `/api/aircraft` or to your receiver's `aircraft.json`; without it the page
  is left out. While it is showing, the screen refreshes every 5 seconds.
- **Ships:** every vessel heard within `AIS_RANGE_KM` (40 km by default) in
  the last half hour, on the same map, framed on where the ships are rather
  than on your station. Ships under way are hulls pointing along their
  heading, with a trail; stopped ones are dots. Cargo is blue, tankers orange,
  passenger boats and ferries green, everything else grey: only about a third
  of vessels say what kind they are. Names are shown wherever they fit. Needs
  a free key from [aisstream.io](https://aisstream.io/) in `AISSTREAM_API_KEY`;
  without one the page is left out.
- **Space weather alerts:** NOAA's alerts, warnings and watches from the last
  24 hours.

ShackWall connects to APRS-IS receive-only, as your callsign with `-SW` after
it and passcode -1, the way APRS-IS documents for clients that never
transmit; you don't need a passcode. Set `APRS_SERVER` to your region's
server (see `shackwall.env.example`).

Passes are worked out on the backend from the orbits, for the ISS, SO-50,
AO-27, AO-123, RS-44, AO-7, FO-29, JO-97, AO-73 and AO-91 unless you list
others by NORAD number in `SATELLITES`. Passes that never climb above
`SAT_MIN_ELEVATION` (10° by default) are left out.
There is no live lightning map: the one community network, Blitzortung, only
shares its data with people who run a detector. Weather is US-only, because it
comes from the National Weather Service.

Everything is sized relative to the screen, so 720p, 1080p and 4K show the same
layout. The smallest text is about 12 mm tall on a 55" TV, at any resolution.

## How it works

A small Python backend runs on an always-on Linux machine on your network. It
fetches each data source on that source's own schedule, caches the results and
serves one web page. Every screen in the house reads from the backend, never
from the data providers directly. Each provider sees one polite client no
matter how many screens are open, and any API keys stay on the server.

The page scales itself to the screen: 720p, 1080p and 4K TVs, and tablets.

### Old Chromecasts

A classic Chromecast (the 2nd-gen "anchovy", for one) shows a cast page in a
browser from about 2019, older than Chrome 80, and it never updates. One piece
of newer JavaScript, such as `??` or `?.`, stops the whole script there: the
page shows its frame and no data. So `frontend/app.js` and `app.css` keep to
what Chrome 75 understands: no `??`, `?.`, `||=` or numeric separators, no
`:is()`, `inset` or `aspect-ratio`, and no `gap` in flex layouts (grids are
fine). The street maps on the APRS, aircraft and ships pages need a newer
browser; without one they fall back to a plain background.

## Inspiration

Inspired by LB0FI's video
[I made a HAM RADIO INFO DISPLAY!](https://youtu.be/c65HqK48vzQ), an
ESP32-P4 panel built with Claude. ShackWall is an independent project and isn't
affiliated with LB0FI or Elecrow.

## Data sources

Each source is used within its published terms. ShackWall identifies itself
in every request and caches politely.

| What | Source | Terms in short |
|---|---|---|
| Solar flux, K/A index, alerts | [NOAA SWPC](https://www.swpc.noaa.gov/) | US government data |
| Band conditions | [HAMQSL.com](https://www.hamqsl.com/solar.html) by N0NBH | Credit asked for, shown on the panel; fetched once an hour, kept on disk across restarts |
| Path predictions | [VOACAP](https://www.voacap.com/) (run locally) | Open source |
| Satellite orbits | [CelesTrak](https://celestrak.org/) | No more than one download per 2 hours, failures included; kept on disk and refreshed every 6 |
| Satellite frequencies | [SatNOGS DB](https://db.satnogs.org/) | CC BY-SA 4.0, credited on the page; one request a day, kept on disk |
| POTA spots | [Parks on the Air](https://pota.app/) | No published API terms; read every 2 minutes, one client for all screens; no POTA logo |
| Reception reports | [PSKReporter](https://pskreporter.info/), via [mqtt.pskreporter.info](https://www.mqtt.pskreporter.info/) by Tom M0LTE | Live feed, no account or polling; one connection subscribed to your grid square only |
| Weather and alerts | [US National Weather Service](https://www.weather.gov/documentation/services-web-api) | Open data, free for any use; each product fetched only as often as its Cache-Control says it changes |
| APRS stations | [APRS-IS](https://www.aprs-is.net/) | One receive-only connection, filtered on the server to your range; not aprs.fi, whose terms only allow fetching while someone is looking |
| APRS map | [OpenFreeMap](https://openfreemap.org/), OpenStreetMap data | No key or limits; © OpenMapTiles © OpenStreetMap contributors, shown on the map |
| Aircraft | Your own ADS-B receiver: [FlightBoard](https://github.com/gonzalu/FlightBoard)'s API or any dump1090/readsb `aircraft.json` | Your data, on your network; read every 5 seconds |
| Ships | [aisstream.io](https://aisstream.io/) | Free key; one server-side WebSocket (never from a browser), compressed, filtered to your area; an account allows three at once |
| World map | [Natural Earth](https://www.naturalearthdata.com/) 1:110m land, as [world-atlas](https://github.com/topojson/world-atlas) TopoJSON | Public domain; world-atlas is ISC |

SOTA spots aren't included. The SOTA API's terms don't allow software written
with AI to connect without the SOTA Management Team's approval.

## Licence

[Apache-2.0](LICENSE).
