# Changelog

Versions of the MVXSDKMaps binary published in this repository. Each version is a
[GitHub Release](https://github.com/MapVX/sdk-ios/releases) with
`MVXSDKMaps.xcframework.zip` attached.

## [1.6.1]

- With an active route (`setCurrentShowingRoute`), the user's dot follows it. Only the locations
  handed to the app were moved onto the route; the map drew its dot from the raw ones.
- GPS locations follow indoor routes too. GPS has no floor, so the indoor steps were skipped: a
  location with no floor now moves onto the route's steps on the floor in view when it is within
  the fix's own accuracy (5 m at least, 25 m at most). Its floor stays unknown.

## [1.6.0]

- **The SDK calls `api.mapvx.app`** instead of `api.mapvx.com` and `public-api.mapvx.com`. An app
  or network that allows hosts by name must allow it, and must keep allowing `api.mapvx.com` for
  beacon positioning. The first open after the update needs a connection: answers kept offline by
  an earlier version are not reused.
- Offers and events of a place, as on the MapVX web SDK: `getOffers`, `getEvents` and
  `getEventOccurrences`.
- The 3D scene published for a map, experimental: `getScene3DConfig` reads it and `setScene3D`
  gives it to a map. 3D models are drawn with their textures.
- `getNearbyPlaces` returns the key's places, nearest first; it always failed. `getPublicPlace`
  returns the place's floor.
- `PlaceDetailResponse` keeps `source`, `hasMessagePoints`, `accessibleRoutes`, `indoorOutdoor`,
  `showIndoorMaps` and `popup` when it is encoded.
- A map reused for another place replaces its 3D scene; it used to keep the first one.

## [1.5.0]

- **Check your `setCamera(config:)` calls when you update.** `zoom` is now the zoom level it was
  documented as (typically 10-20), as on Android and the web. It was used as an altitude in
  metres, so an app that passed metres to work around it must pass a zoom level.
- **`animationDuration` is now used, in milliseconds**, as on Android and the web. It was
  documented in seconds and ignored, so an app that passed `1.0` must pass `1000`. It is now
  optional: left out, or zero or less, the change takes 300 ms, as before.
- A marker without a floor calls the loading callback set with `setCallback`.

## [1.4.1]

- A marker turned with the map (the route's animated marker) or shrunk on a pitched map takes
  taps where it is drawn, not in the blank space beside it.

## [1.4.0]

- A marker's icon anchor and box, as on the MapVX web SDK: `setIconAnchor` puts a point of
  the icon on the coordinate (the centre, by default, or an edge's middle or a corner) and
  `setIconBox` says which part of the image is the marker. The name sits beside that box,
  and only the box blocks other names, so a pin drawn with room for its shadow or a count
  bubble keeps its name beside its badge. A marker that sets neither looks as in 1.3.0.
- A marker's whole name takes taps (a tap past its first few points selected nothing), and a
  marker is laid out left to right in a right-to-left app, its name still in the app's
  direction.

## [1.3.0]

- Marker names give way, as on the MapVX web SDK: a marker's icon always shows, and its
  name moves to a free side (right, top, left, bottom) or hides when it would cover another
  marker's icon or name. On by default; `setLabelPriority` puts a name first,
  `setMarkerLayout` sets the padding and a zoom below which only icons show, or turns it off
  (1.2's overlapping names). `setMarkerLabelsShownCallback` tells the app which markers show
  their name.
- `setTextMaxWidth`: a marker's name wraps at that width.
- A marker image wider than tall sits on its coordinate (it was off to the side), a name
  starts beside its icon (it began 35 pt in, over a wide badge), `setDraggable(true)` works,
  and a marker updated in place shows its new look.

## [1.2.0]

- Place data for a directory: a venue's categories (`PlaceDetail.categories`, read from
  its `properties`, which the SDK used to drop), and the place fields the MapVX web SDK
  has (`logoUrl`, `clientId`, `hidePlace`, `visibility`, banners, localized descriptions).
  Opening hours for a date (`forDate`, holidays first). A malformed value in a place no
  longer drops the whole field.
- Taps that say what was tapped: `setMapTapCallback` with the MapVX ids of the places
  under the tap on the floor in view, and `setMarkerTapCallback` with the marker's id.
- `MapVXSDK.getPlacesByInput`: the server-side place search the MapVX web SDK uses
  («mcd» finds «Mc Donalds»), async and cancellable, optionally ranked near a position.
- Place labels laid out by the map: `setPlaceLabels` draws a logo or category icon with
  the place's name under it, by priority and zoom, each only where it has room; the
  map's own names give way to them. A logo that can't be downloaded for now (offline,
  a busy server) shows the icon and is asked for again later.
- A venue switch names the new venue's institution from its first request:
  `MapVXSDK.setParentPlace(_:institutionId:completion:)` (and the map controller's
  `setParentPlace(_:institutionId:)`) installs it with the parent place, so the map's
  style, places and search right after a switch no longer carry the previous venue's.

## [1.1.0]

- A map opened once online opens again offline. When the MapVX API can't be reached,
  the map style, the place and its floors, the sub-places and the configuration come
  from the last answers the SDK kept, and MapLibre draws the tiles it already has.
  Online nothing changes. Routes and searches by position are never answered from
  the cache.

## [1.0.0]

First public release of the MapVX iOS SDK, distributed with Swift Package Manager.

- Indoor and outdoor maps on MapLibre, with floor filtering and 3D indoor rendering.
- Positioning that fuses GPS and Bluetooth beacons, and accessible route navigation.
- Requires iOS 15.6+ and Xcode 26+. Swift Package Manager resolves MapLibre
  from 6.23.0.
- The SDK sends no analytics.
