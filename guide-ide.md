# Maps with Flutter and OpenStreetMap

Build a responsive trip planner from Naini Junction to NCZCC in Prayagraj. Add a map, find both places, draw a road route and show the trip distance.

Install [Antigravity IDE](https://antigravity.google/download/), [Git](https://git-scm.com/downloads) and [Chrome](https://www.google.com/chrome/). Open Antigravity and sign in. Paste commands into its terminal and prompts into the project agent chat.

## 1. Set up Flutter
**Windows · PowerShell.** Paste this in the IDE terminal. Keep this terminal open for the next two steps.
```powershell
if (-not (Get-Command flutter -ErrorAction SilentlyContinue)) {
  $sdk = Join-Path $env:LOCALAPPDATA 'devfest-flutter'
  if (-not (Test-Path "$sdk/bin/flutter.bat")) {
    git clone -b stable --depth 1 https://github.com/flutter/flutter.git $sdk
    if ($LASTEXITCODE -ne 0) { throw 'Flutter download failed. Check Git and retry.' }
  }
  $env:Path = "$sdk/bin;$env:Path"
}
flutter devices
```

**macOS or Linux · Terminal (zsh or bash).** Use the same terminal for the next two steps. For Linux system packages or macOS command-line tools, see [Flutter prerequisites](https://docs.flutter.dev/install/manual).
```bash
if ! command -v flutter >/dev/null; then
  sdk="$HOME/devfest-flutter"
  if [ ! -x "$sdk/bin/flutter" ]; then
    git clone -b stable --depth 1 https://github.com/flutter/flutter.git "$sdk"
  fi
  export PATH="$sdk/bin:$PATH"
fi
flutter devices
```

**Expected result** The device list includes Chrome (web). 

## 2. Create your Flutter project
In the same terminal, paste this block. It uses a folder called **prayagraj_maps_lab** in your home directory. On a repeat visit, reopen your existing project and continue at Run the default app in Chrome.
```sh
cd ~
flutter create --platforms=web,android,ios prayagraj_maps_lab
cd prayagraj_maps_lab
ls pubspec.yaml
```

**Expected result** The last line lists pubspec.yaml in your new project.

## 3. Run the default app in Chrome
From that project terminal, run the command below. In Antigravity, use **File → Open Folder** to open **prayagraj_maps_lab** in a new window so the running terminal stays available. Use the agent panel in the project window for the next step. If the agent cannot find Flutter, tell it the SDK path from step 1 or choose that folder when prompted.
```sh
flutter run -d chrome
```

**Expected result** Click the + button once in Chrome. The counter changes from 0 to 1. Continue to the next step.

## 4. Make room for the map

Paste this into the Antigravity agent. After edits, press capital R in the running Flutter terminal. If dependencies change, stop with q and run flutter pub get, then flutter run -d chrome.
```text
Replace the counter with a screen titled Prayagraj Maps. Add an interactive map
canvas
that fills the space below the title. Use flutter_map and latlong2. Install the
needed packages. Leave the tile layer
empty for this step. Keep the map usable at phone and laptop widths.
```

**Expected result** Resize the preview. The blank map area still fills the space below “Prayagraj Maps.”

## 5. Add OpenStreetMap
```text
Add the OpenStreetMap raster tile layer at
https://tile.openstreetmap.org/{z}/{x}/{y}.png. Center the map on Prayagraj at
latitude 25.43, longitude 81.85, zoom 12. Enable pan and zoom. Show “©
OpenStreetMap
contributors” on the map and link it to https://www.openstreetmap.org/copyright.
Use
normal tile caching and identify native requests with the app ID. On Android,
enable
internet access in the main manifest.
```

**Expected result** Zoom in on the Yamuna. New street detail appears and the map credit stays visible.

## 6. Search for a start and destination
```text
Add From and To search fields with a Show trip button. Search a small built-in
list by
partial name, ignoring case. Include Naini Junction (25.393558, 81.859875) and
North
Central Zone Cultural Centre (25.463744, 81.823879), searchable as NCZCC.
Coordinates
here are latitude, longitude. Let me select a result in each field. On Show trip,
mark
both places, label the pins and fit both in view. Show a hint if a selection is
missing.
```

**Expected result** Search “Naini” and “NCZCC”, select each result and press **Show trip**. Both labeled pins appear together on the map.

## 7. Get the road geometry from OSRM
Open Source Routing Machine (OSRM) returns the road path between two coordinates. Start with the saved workshop trip. Use **Get live route** to compare it with a fresh result when the service is available.
```text
Add driving directions to the existing map. For the Naini-to-NCZCC trip, Show trip
should draw the saved OSRM sample below, labeled “Saved route”. Its distance is
13803.2 metres and duration is 890.8 seconds. These simplified sample pairs are
longitude,latitude in travel order:
81.859875,25.393558  81.859136,25.397015  81.857116,25.396589
81.856323,25.395371  81.857284,25.396636  81.859600,25.397254
81.869393,25.402371  81.868202,25.406433  81.864328,25.408655
81.857057,25.414352  81.860528,25.416114  81.861949,25.417959
81.860919,25.431641  81.861245,25.434336  81.862610,25.436997
81.862892,25.440193  81.867605,25.442519  81.863336,25.448172
81.863577,25.449379  81.859726,25.456065  81.854300,25.458157
81.848497,25.457952  81.844741,25.458879  81.823305,25.461135
81.823879,25.463744

Add a Get live route button. On click, send one GET to
https://router.project-osrm.org/route/v1/driving/ followed by the two selected
lon,lat
pairs separated by a semicolon. Append ?overview=full&geometries=geojson. Read
routes[0].geometry.coordinates, convert each pair for the map, and replace the
saved
line with the live road geometry. Keep its distance and duration. Label the result
“Live route” and keep the whole route in view. Cache success by ordered endpoints.
On
timeout, NoRoute or network failure, keep the pins and any matching saved route,
show
the error and offer Retry. Never reuse the forward sample for a different trip.
```

**Expected result** Show the Naini → NCZCC trip and zoom in over the Yamuna. Follow the line onto **Naini Bridge**. The saved sample shows the workshop crossing even when the live service is busy.

## 8. Test the failure and retry path
```text
Add a small “Fail next request” test control. It should make exactly the next Get
live
route request use the same error handling as a real network failure, even if a
route
was cached. Reset the control after one use. Retry should make a real request.
Keep
the current selections throughout.
```

**Expected result** Start from a fresh preview, select Naini Junction → NCZCC and press **Show trip**. Turn on **Fail next request**, press **Get live route**, then **Retry**. The saved crossing stays visible during failure. A successful retry changes the label to **Live route**. If the service is unavailable, the saved route stays labeled and Retry remains available.

## 9. Swap From and To
```text
Add a Swap button between From and To. Swap the selected places and pin labels,
then
request the driving route in the new direction. Clear the old line and stale trip
details while loading. Use a cached result only for the same ordered pair. Keep
Retry
available on failure.
```

**Expected result** Tap Swap once. NCZCC becomes the start, and a successful result follows the return trip to Naini Junction.

## 10. Show distance and driving time
```text
Under the map, show the current route distance in kilometres to one decimal place
and
estimated driving time in whole minutes. Use the distance and duration from the
active
OSRM result or its matching saved sample. Update both when the route changes and
hide
them when no route is selected.
```

**Expected result** Select Naini → NCZCC and view the saved sample in a fresh session. The summary reads **13.8 km · 15 min**.

## 11. Reopen the Flutter project
Keep your **prayagraj_maps_lab** folder, or zip it and extract it on another computer. Open the folder containing **pubspec.yaml** in Antigravity. With Flutter on your terminal PATH (rerun step 1 if needed), paste this in the project terminal.
```sh
flutter pub get
flutter run -d chrome
```

**Expected result** Your local copy opens in Chrome and can display the saved Naini → NCZCC trip.

