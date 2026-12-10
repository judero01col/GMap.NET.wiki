GMap.NET.Blazor is a Razor class library for interactive Leaflet maps on .NET 6 through .NET 10. The web demo uses Blazor Server and can render browser-accessible raster sources or raster tiles served through GMap.NET.Core.

## Install from NuGet

From your Blazor or .NET MAUI Blazor Hybrid project directory, install the package. The library targets .NET 6 through .NET 10. Blazor Web Apps with Interactive Server require .NET 8 or later.

```sh
dotnet add package GMap.NET.Blazor
```

In Visual Studio's Package Manager Console, use `Install-Package GMap.NET.Blazor`.


## Running the Blazor demos

### Web demo

Build the web demo with the .NET 10 SDK or later. Install the ASP.NET Core runtime for the target you want to run, then choose `net6.0`, `net7.0`, `net8.0`, `net9.0`, or `net10.0`. Run from the repository root.

```powershell
dotnet run --project Demo/Demo.WebBlazor --framework net8.0
```

Open [the local demo](http://localhost:5184). The default setup loads Leaflet and OpenStreetMap tiles over the network. Choose a base map in **Map provider**. The selector lists the Core catalog and explains which entries need credentials, a local file, or a projection other than Web Mercator. Some entries use legacy services or cover only specific areas.

On wide screens, the left panel contains the provider, layer visibility, search, and tile cache. The right panel contains overlays, route tools, import and export, and animations. On smaller screens, the panels move below the map.

Use **Coordinates and search** to jump to a latitude and longitude or look up a place. Click or drag the position pin to set the current location. Use **Markers and polygons** to add, move, or remove overlays, then use **Routes** to set the endpoints and fit the resulting path. Routing and geocoding use the selected provider when it supports the relevant service. The demo uses OpenStreetMap as the fallback for providers without that service.

Use **Export and animation** to transfer overlay data as JSON or save the visible map as SVG. The SVG includes raster tiles the browser can read. The panel also offers a performance test, simulated transport, and live Vilnius vehicle positions. The web map uses a fixed north-up orientation.

### Android Blazor Hybrid demo

The Android sample hosts `GMapControl` in a .NET MAUI `BlazorWebView`. It runs the Razor component and its bundled Leaflet assets on the device. The OpenStreetMap base layer downloads tiles over HTTPS. The landmark markers and route are included as sample data.

The **Map provider** selector in [MapDemo.razor](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.AndroidBlazor/Components/MapDemo.razor) uses the `GMapProviders` instances directly for Google Maps, Google Satellite, Bing Maps, Bing Satellite, ArcGIS World Street, and ArcGIS World Topo. The selected provider is passed to `GMapControl.MapProvider`, and GMap.NET.Core supplies its raster tiles to the local WebView. The initial OpenStreetMap layer uses the public tile URL directly.

Use the .NET 10 SDK with the `maui-android` workload and an Android emulator or device. The app requires Android API 24 or higher. From the repository root, run:

```powershell
dotnet workload restore Demo/Demo.AndroidBlazor/Demo.AndroidBlazor.csproj
dotnet build Demo/Demo.AndroidBlazor/Demo.AndroidBlazor.csproj -t:Run -f net10.0-android
```

The Android demo defaults to .NET 10. To build for an earlier target, select a .NET SDK with the corresponding MAUI Android workload, verify the SDK with `dotnet --version`, and pass `AndroidDemoFramework`. This also selects the matching target for the Core and Blazor project references. The .NET 7 SDK with its MAUI Android workload and JDK 11 can build the .NET 6 and 7 targets.

```powershell
dotnet build Demo/Demo.AndroidBlazor -p:AndroidDemoFramework=net8.0
```

The Android project can also be opened directly in Visual Studio with the .NET MAUI tools installed. Use the **Base map**, **Landmarks**, and **Route** switches to toggle layers, select **Fit route** to center the sample route, or tap the map to read coordinates. [Android demo source](https://github.com/judero01col/GMap.NET/tree/master/Demo/Demo.AndroidBlazor)


#### Configure the Android demo

Android uses the shared [demo appsettings.json](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.WebBlazor/appsettings.json). The [Android project](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.AndroidBlazor/Demo.AndroidBlazor.csproj) includes it as a MAUI asset, which becomes `assets/appsettings.json` in the APK. At startup, [MauiProgram](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.AndroidBlazor/MauiProgram.cs) opens the packaged file and adds its JSON to the MAUI configuration. It then calls [ProviderCredentials.Configure](https://github.com/judero01col/GMap.NET/blob/master/Demo/Shared/ProviderCredentials.cs) for the Google and Bing providers used by the demo.

For a local Bing test, set `BingClientKey` under `MapTiles` in [appsettings.Development.json](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.WebBlazor/appsettings.Development.json) and build in Debug. MAUI loads it after `appsettings.json`. The Development key takes precedence and any omitted keys come from the base file.

```json
{
  "MapTiles": {
    "BingClientKey": "YOUR_BING_MAPS_KEY"
  }
}
```

Rebuild and redeploy the app so the emulator or device receives the updated APK. `MauiProgram` passes the `MapTiles` settings to `ProviderCredentials`, which trims the key and assigns it to `GMapProviders.BingMap.ClientKey` and `GMapProviders.BingSatelliteMap.ClientKey` when set. A blank key leaves both providers at their defaults.

Release APKs include the base file. Anyone with a Debug APK can read both packaged settings files, so keep real credentials out of shared builds and source control.

## Embed the map in an application

Install `GMap.NET.Blazor` and enable Interactive Server in a Blazor Web App, or use Blazor Server on .NET 6 or 7. When building from source, use a project reference to `GMap.NET.Blazor`. The demo host shows how to load Leaflet CSS and JavaScript ahead of Blazor and configure the static assets. [Demo host](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.WebBlazor/Pages/_Host.cshtml) · [Server startup](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.WebBlazor/Program.cs)

This example is a page in a Blazor Web App on .NET 8 or later. In Blazor Server and MAUI Blazor Hybrid, the host supplies interactivity. The default layer is OpenStreetMap.

```razor
@page "/map"
@using GMap.NET
@using GMap.NET.Blazor
@using static Microsoft.AspNetCore.Components.Web.RenderMode
@rendermode InteractiveServer

<GMapControl Position="@center" Zoom="14" Markers="@markers" />

@code {
    private readonly PointLatLng center = new(10.99337, -74.79731);
    private readonly GMapMarker[] markers =
    {
        new(new PointLatLng(10.99389, -74.80694), "Estadio Romelio Martínez")
    };
}
```

Use `Markers`, `Routes`, `Polygons`, and `Images` to display `GMapMarker`, `GMapRoute`, `GMapPolygon`, and `GMapImage` overlays. `MapClicked` returns a `PointLatLng`. A `GMapRoute` can also be constructed from a Core `MapRoute` returned by a routing provider.

Set `MapProvider` inside the interactive page to load raster tiles through a Core Web Mercator provider. For a browser-accessible raster URL template with attribution, set `TileLayer`. The web demo uses this approach with its tile endpoint and keeps provider credentials on the server. [Core tile host example](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.WebBlazor/DemoMap.cs)

## Configure demo providers

For Blazor Web, put defaults under `MapTiles` in [appsettings.json](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.WebBlazor/appsettings.json) and overrides in the same section of [appsettings.Development.json](https://github.com/judero01col/GMap.NET/blob/master/Demo/Demo.WebBlazor/appsettings.Development.json). The launch profile sets `ASPNETCORE_ENVIRONMENT` to `Development`, so ASP.NET Core loads the override file after the base file. Add only the keys you want to replace.

See the [demo credential table](Configuring-Map-Providers#configure-demo-credentials) for all keys and the providers that use them. For `CustomMapProvider`, set `MapTiles:CustomTileUrl` to an HTTPS tile template containing `{z}`, `{x}`, and `{y}`.

The legacy Yahoo satellite and hybrid entries appear as unavailable in the demo. To supply the required display credits for an online source, set `MapTiles:Providers:<provider-guid>:Attribution` and `MapTiles:Providers:<provider-guid>:AttributionUrl` in ASP.NET Core configuration. For geographic services, see [Routing and Location Services](Routing-and-Location-Services).

## Use MBTiles and the browser cache

Set `MbTilesPath` to a local raster MBTiles file containing PNG, JPEG, or WebP tiles. Core reads the tiles and the demo uses the tileset's zoom limits and attribution. Set `Attribution` and `AttributionUrl` if the data source requires different text or a link.

```json
{
  "MapTiles": {
    "MbTilesPath": "C:/maps/barranquilla.mbtiles"
  }
}
```

With the MBTiles layer selected, open **Tile cache and area**. Choose server-only, server-and-cache, or cache-only tile access. To prefetch, select two corners on the map. The demo prefetches up to 64 tiles at the current zoom. Use this panel to clear, export, or import the browser tile cache. The interactive controls still require a running Blazor server in cache-only mode.
