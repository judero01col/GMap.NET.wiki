## Select a provider

Import `GMap.NET.MapProviders` and assign the desired provider to the control's `MapProvider` property. `GMapProviders.List` contains the registered providers. Check that your build contains the intended provider before adding it to a selection list. A geocoder or routing API can be used independently of the map background.

Configure credentials before selecting a provider. Read them from application configuration or environment variables, restrict credentials to the services the application uses, and keep them out of source code and logs. The examples below assume the variables holding credentials have already been loaded.

## Configure demo credentials

The demos share [appsettings.json](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.WebBlazor/appsettings.json). Put each credential under `MapTiles`. The names below are relative to that section, so `BingClientKey` is read as `MapTiles:BingClientKey`.

[ProviderCredentials.Configure](https://github.com/judero01col/GMap.NET/blob/master/Demo/Shared/ProviderCredentials.cs) reads the settings supplied by each demo, trims the values, and applies them to the provider instance. For layers that require credentials, it reports which setting is missing. Blazor Web shows that message beside the unavailable layer.

| Provider or service | Key under `MapTiles` | What it configures |
| --- | --- | --- |
| Google Maps services | `GoogleApiKey` | Google APIs such as geocoding, place search, routing, and GPS snapping. Enable the APIs you use. |
| GraphHopper | `GraphHopperApiKey` | Routing and geocoding through `OpenStreetMapGraphHopper`. |
| Bing Maps | `BingClientKey` | Optional client key for Bing layers. Android applies it to Bing Maps and Bing Satellite. |
| Azure Maps | `AzureSubscriptionKey` | Subscription key for Azure tile layers. |
| MapTiler Cloud | `MapTilerApiKey` | MapTiler Streets and its tile metadata. |
| Mapbox | `MapboxAccessToken` | Mapbox Streets and Satellite. |
| Stadia Maps | `StadiaApiKey` | Stadia Stamen tile layers. |
| TomTom Orbis | `TomTomApiKey` | TomTom Streets and Satellite. |
| Nearmap | `NearMapApiKey` | `NearMap` vertical imagery. |
| Legacy HERE | `HereAppId` and `HereAppCode` | Both values are required for the legacy HERE providers. |

### Development settings and precedence

The demos use the shared [appsettings.json](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.WebBlazor/appsettings.json) by default. To override individual settings during development, create `Demo/Demo.WebBlazor/appsettings.Development.json` next to it in your checkout. [Git ignores this optional file](https://github.com/judero01col/GMap.NET/blob/master/.gitignore), so each checkout can have its own values.

Add only the `MapTiles` keys you want to override. For example, to try Bing:

```json
{
  "MapTiles": {
    "BingClientKey": "YOUR_BING_MAPS_KEY"
  }
}
```

When active, the Development file takes precedence per key. Omitted keys retain their values from `appsettings.json`. An explicit empty string overrides the base value with an empty string. If the local file is missing, the demos use `appsettings.json` for all file-based settings.

#### Configure the desktop demos

WinForms, WPF, and Avalonia copy the base file to their build output. Debug builds also copy the local Development file when it exists. [DesktopSettings](https://github.com/judero01col/GMap.NET/blob/master/Demo/Desktop/DesktopSettings.cs) reads both files from the output folder. Release builds use the base file. The Development file is excluded from desktop publishing.

#### Configure Blazor Web and Android

- **Blazor Web.** The launch profile sets the ASP.NET Core environment to `Development`. In that environment, ASP.NET Core loads the local file after `appsettings.json` if it exists. The environment controls this behavior independently of the build configuration. The local file is excluded from publishing.
- **Android.** [MauiProgram](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.AndroidBlazor/MauiProgram.cs) loads `assets/appsettings.json` from the APK. A Debug build includes the local Development file as an additional asset if it exists at build time. Release APKs and Debug APKs built without the local file use only the base JSON. Rebuild and redeploy to apply edits. APK assets are readable, so keep real credentials out of shared APKs. [Android configuration example](Blazor-Guide#configure-the-android-demo)

## Map layers and credentials

| Provider | Registered layers | Setup |
| --- | --- | --- |
| OpenStreetMap | `OpenStreetMap` | The public raster endpoint takes no API key. Keep attribution visible, use an identifying User-Agent, and follow the public server's usage policy. [Tile usage policy](https://operations.osmfoundation.org/policies/tiles/) |
| Google Maps | `GoogleMap`, `GoogleSatelliteMap`, `GoogleHybridMap`, `GoogleTerrainMap` | These are the existing Google tile providers. The APIs configured with `GMapProviders.GoogleMap.ApiKey` are described below. |
| Azure Maps | `AzureMap`, `AzureDarkMap`, `AzureSatelliteMap`, `AzureHybridMap`, `AzureTerrainMap`, `AzureTrafficMap`, `AzureWeatherRadarMap`, `AzureWeatherInfraredMap` | Set `AzureMap.SubscriptionKey` as a shared default, or set a key on a specific layer. [Azure authentication](https://learn.microsoft.com/en-us/azure/azure-maps/azure-maps-authentication) |
| MapTiler Cloud | `MapTilerStreets` | Call `Configure(apiKey)`. This loads TileJSON with the tile template, attribution, and zoom limits. [MapTiler Maps API](https://docs.maptiler.com/cloud/api/maps/) |
| Mapbox | `MapboxStreets`, `MapboxSatellite` | Call `Configure(accessToken)` on each layer used. Streets uses the classic streets-v12 style via Static Tiles. Satellite uses Raster Tiles and reads attribution from TileJSON. [Mapbox tiles](https://docs.mapbox.com/help/dive-deeper/mapbox-in-openlayers/) |
| Stadia Maps | `StadiaStamenToner`, `StadiaStamenTerrain`, `StadiaStamenWatercolor` | Call `Configure(apiKey)` on each layer used. Toner and Terrain return PNG through zoom 20. Watercolor returns JPEG through zoom 16. [Stadia raster tiles](https://docs.stadiamaps.com/raster/) |
| TomTom Orbis | `TomTomStreets`, `TomTomSatellite` | Call `Configure(apiKey)` on each layer used. Streets uses the light style through zoom 22 and Satellite serves imagery through zoom 19. [Streets endpoint](https://docs.tomtom.com/map-display-api/documentation/tomtom-orbis-maps/v2/raster/raster-tile) · [Satellite endpoint](https://docs.tomtom.com/map-display-api/documentation/tomtom-orbis-maps/v2/raster/satellite-tile) |
| Bing Maps | `BingMap`, `BingSatelliteMap`, `BingHybridMap` | Set `ClientKey` on the Bing provider you use. An existing Bing Maps account and access to the corresponding service are required. |
| HERE | `HereMap`, `HereSatelliteMap`, `HereHybridMap`, `HereTerrainMap` | The current providers use the legacy `AppId` and `AppCode` fields. Confirm your account can use the old endpoint. [HERE migration guide](https://docs.here.com/map-rendering/docs/migration-guide-raster-tile-api) |
| ArcGIS | `ArcGIS_World_Street_Map`, `ArcGIS_World_Topo_Map`, `ArcGIS_Imagery_World_2D_Map`, and other entries in `GMapProviders.List` | The registered providers point to specific ArcGIS services. Check access, attribution, and usage terms for the service you select. |

### Configure a keyed tile provider

```csharp
var provider = GMapProviders.MapTilerStreets;
provider.Configure(mapTilerApiKey);
map.MapProvider = provider;
```

Call `Configure` once during setup. MapTiler and Mapbox Satellite make a network call during configuration to load metadata. MapTiler, Mapbox, Stadia Maps, and TomTom bypass the persistent GMap.NET tile cache.

For header-based Azure Maps authentication, leave `AzureMap.SubscriptionKey` empty and supply the headers through `GMapProvider.WebRequestFactory`.

### Display attribution

Keep provider attribution visible. For Azure Maps, call `GetAttribution(visibleBounds, zoom)` for the displayed Azure layers and show the resulting text. A hybrid map includes more than one layer in `Overlays`. Add links, logos, and other credits wherever the provider requires them. [Azure attribution](https://learn.microsoft.com/en-us/azure/azure-maps/how-to-show-attribution) · [MapTiler attribution](https://docs.maptiler.com/guides/map-design/attribution/add-attribution/) · [Mapbox attribution](https://docs.mapbox.com/help/dive-deeper/attribution/) · [Stadia attribution](https://docs.stadiamaps.com/attribution/) · [TomTom notices](https://docs.tomtom.com/tomtom-orbis-maps/documentation/copyright)

## Configure service APIs

| Service | Required key or API | GMap.NET entry point |
| --- | --- | --- |
| Google address geocoding | Enable Geocoding API and set `GoogleMap.ApiKey`. | `GetPoint`, `GetPoints`, and `GetPlacemark` |
| Google place search | Enable Places API (New) and authorize it for `GoogleMap.ApiKey`. | `SearchPlaces` returns the first page of text results. |
| Google routes and directions | Enable Routes API and authorize it for `GoogleMap.ApiKey`. | `GetRoute` and `GetDirections` |
| Google GPS snapping | Enable Roads API and authorize it for `GoogleMap.ApiKey`. | `GetRoadsRoute` |
| GraphHopper routing and geocoding | Set `GMapProviders.OpenStreetMapGraphHopper.ApiKey`. | Use `OpenStreetMapGraphHopper` for service calls. |

```csharp
var google = GMapProviders.GoogleMap;
google.ApiKey = googleApiKey;
var places = google.SearchPlaces("Museums in Barranquilla, Colombia");
```

## Removed tile providers

The catalog no longer includes the retired Osmarender (Tiles@home) and OpenMapSurfer layers. The cleanup also removed the remaining legacy tile adapters and their demo references. [Provider removal commit](https://github.com/judero01col/GMap.NET/commit/5a67bd2)

## Provider test results

The .NET 10 run for the provider removal change passed all 9 offline tests and all 19 integration tests. The integration suite covered Google Maps, GraphHopper, and OpenStreetMap.

All 11 live tile requests returned raster images for the Paris sample at zoom 10, tile X 518 and Y 352. The run used local Development credentials where required. The results describe this sample and configuration.

| Provider | PNG layers | JPEG layers |
| --- | --- | --- |
| OpenStreetMap | Standard | |
| Google | Maps | Satellite |
| MapTiler | Streets | |
| Mapbox | Streets | Satellite |
| Stadia | Stamen Toner and Terrain | Stamen Watercolor |
| TomTom Orbis | Streets | Satellite |

## Troubleshoot a blank map or denied request

The 2.2.5 release notes summarize the tile download audit across 97 Core provider entries. The audit used default settings and sampled coordinates. Availability can vary by location and provider configuration. [Tile download audit](https://github.com/judero01col/GMap.NET#version-225)

- Verify the app is using a build that contains the provider and the control is set to a supported zoom.
- Confirm that the key belongs to the correct service and that its restrictions permit requests from the application.
- Check the response status. A 401 or 403 can indicate an invalid key, a missing API permission, or a restriction. A 429 indicates a rate limit.
- Check `GMaps.Instance.Mode`. A provider using online tiles needs a network-enabled mode for cache misses.
- If a request succeeds and the map still looks blank, check that the control has a nonzero size, a valid center, and an initialized UI layout.

For C# examples, see [Routing and Location Services](Routing-and-Location-Services).
