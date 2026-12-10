## Select a provider

Import `GMap.NET.MapProviders` and assign the desired provider to the control's `MapProvider` property. `GMapProviders.List` contains the registered providers. Check that your build contains the intended provider before adding it to a selection list. A geocoder or routing API can be used independently of the map background.

Configure credentials before selecting a provider. Read them from application configuration or environment variables, restrict credentials to the services the application uses, and keep them out of source code and logs. The examples below assume the variables holding credentials have already been loaded.

## Configure the desktop demos

The shared [demo appsettings.json](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.WebBlazor/appsettings.json) provides the defaults for Blazor Web and the WinForms, WPF, and Avalonia demos. The desktop projects copy it to their build output. For local credentials, create `Demo/Desktop/appsettings.Local.json` with the following structure and rebuild the demo. Each demo loads settings from its executable directory. The local file is ignored by Git and excluded from publish output.

```json
{
  "MapTiles": {
    "GoogleApiKey": "",
    "GraphHopperApiKey": ""
  }
}
```

Fill in only the keys needed for the geographic services you use. For the web demo, see the [Blazor Guide](Blazor-Guide).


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

## Troubleshoot a blank map or denied request

The 2.2.5 release notes summarize the tile download audit across 97 Core provider entries. The audit used default settings and sampled coordinates. Availability can vary by location and provider configuration. [Tile download audit](https://github.com/judero01col/GMap.NET#version-225)

- Verify the app is using a build that contains the provider and the control is set to a supported zoom.
- Confirm that the key belongs to the correct service and that its restrictions permit requests from the application.
- Check the response status. A 401 or 403 can indicate an invalid key, a missing API permission, or a restriction. A 429 indicates a rate limit.
- Check `GMaps.Instance.Mode`. A provider using online tiles needs a network-enabled mode for cache misses.
- If a request succeeds and the map still looks blank, check that the control has a nonzero size, a valid center, and an initialized UI layout.

For C# examples, see [Routing and Location Services](Routing-and-Location-Services).
