## Choose a package

| Application | NuGet package | Control namespace | Project folder |
| --- | --- | --- | --- |
| Core library using provider services | [GMap.NET.Core](https://www.nuget.org/packages/GMap.NET.Core) | `GMap.NET` and `GMap.NET.MapProviders` | [Source](https://github.com/judero01col/GMap.NET/tree/master/GMap.NET/GMap.NET.Core) |
| Avalonia | [GMap.NET.Avalonia](https://www.nuget.org/packages/GMap.NET.Avalonia) | `GMap.NET.Avalonia` | [Source](https://github.com/judero01col/GMap.NET/tree/master/GMap.NET/GMap.NET.Avalonia) |
| Blazor Server, Blazor Web App, or .NET MAUI Blazor Hybrid (.NET 6–10) | [GMap.NET.Blazor](https://www.nuget.org/packages/GMap.NET.Blazor) | `GMap.NET.Blazor` | [Source](https://github.com/judero01col/GMap.NET/tree/master/GMap.NET/GMap.NET.Blazor) |
| Windows Forms | [GMap.NET.WinForms](https://www.nuget.org/packages/GMap.NET.WinForms) | `GMap.NET.WindowsForms` | [Source](https://github.com/judero01col/GMap.NET/tree/master/GMap.NET/GMap.NET.WindowsForms) |
| WPF | [GMap.NET.WinPresentation](https://www.nuget.org/packages/GMap.NET.WinPresentation) | `GMap.NET.WindowsPresentation` | [Source](https://github.com/judero01col/GMap.NET/tree/master/GMap.NET/GMap.NET.WindowsPresentation) |
| LINQPad and Windows Forms utilities | [GMap.NET.Utils](https://www.nuget.org/packages/GMap.NET.Utils) | `GMap.NET.WindowsForms.MapUtils` | [Source](https://github.com/judero01col/GMap.NET/tree/master/GMap.NET/GMap.NET.Utils) |


For example, run `dotnet add package GMap.NET.WinForms` in a Windows Forms project. The UI package pulls in Core. Check the package's Frameworks tab for the target frameworks of the version you install. If a provider is listed under **Unreleased** in the [release notes](https://github.com/judero01col/GMap.NET#release-notes), use a build that contains that provider.

For interactive web and Android examples, see the [Blazor guide](Blazor-Guide). To build the libraries from source, see [Building and testing](Building-and-Testing).

## Install from NuGet

Install the NuGet package for your application from Visual Studio's Package Manager Console.

```powershell
Install-Package GMap.NET.Avalonia
Install-Package GMap.NET.Blazor
Install-Package GMap.NET.WinForms
Install-Package GMap.NET.WinPresentation
Install-Package GMap.NET.Utils
Install-Package GMap.NET.Core
```

The utilities package was renamed from `GMap.NET.WinForms.Utils` to `GMap.NET.Utils`. The Avalonia package was renamed from `GMap.NET.WinAvalonia` to `GMap.NET.Avalonia`. With the Windows metapackage retired, install `GMap.NET.WinForms` for Windows Forms or `GMap.NET.WinPresentation` for WPF.

Each active NuGet package includes a README with installation and usage instructions. The project links above lead to the source folders.


## Display a map

In Windows Forms, add a `GMapControl` to the form or create it in code. This example runs inside the form constructor after `InitializeComponent()`.

```csharp
using GMap.NET;
using GMap.NET.MapProviders;
using GMap.NET.WindowsForms;
using GMap.NET.WindowsForms.Markers;
using System.Windows.Forms;
```

```csharp
var center = new PointLatLng(10.98335, -74.802319);
var map = new GMapControl
{
    Dock = DockStyle.Fill,
    MapProvider = GMapProviders.OpenStreetMap,
    MinZoom = 2,
    MaxZoom = 18,
    Position = center,
    Zoom = 13
};

var points = new GMapOverlay("points");
points.Markers.Add(new GMarkerGoogle(center, GMarkerGoogleType.red)
{
    ToolTipText = "Barranquilla, Colombia"
});
map.Overlays.Add(points);
Controls.Add(map);
```

For complete examples with markers, polygons, and routes, see the [WinForms guide](WinForms-Guide) or the [WPF guide](WPF-Guide). For web or hybrid applications, see [Embed the map in an application](Blazor-Guide#embed-the-map-in-an-application).

### Avalonia setup

For a complete example with markers, polygons, and routes, see the [Avalonia guide](Avalonia-Guide).

In the Avalonia view, declare `xmlns:gmap="using:GMap.NET.Avalonia"` and add `<gmap:GMapControl x:Name="Map" />`. After `InitializeComponent()`, set `Map.MapProvider`, `Map.Position`, `Map.MinZoom`, `Map.MaxZoom`, and `Map.Zoom`. Add Avalonia markers to the control's `Markers` collection. [Package README](https://github.com/judero01col/GMap.NET/blob/master/GMap.NET/GMap.NET.Avalonia/README.md) · [Avalonia demo](https://github.com/judero01col/GMap.NET/tree/master/Demo/Demo.AvaloniaUi)

## Draw a route

A routing provider may be different from the map background. This WinForms example uses Google Routes API and draws the returned route on an existing `map`. Enable Routes API and authorize the configured key as described in [Configuring map providers](Configuring-Map-Providers). Run the network request off the UI thread and add the overlay on the UI thread.

```csharp
var google = GMapProviders.GoogleMap;
google.ApiKey = googleApiKey; // Read from application configuration.
var from = new PointLatLng(10.981233, -74.798384);
var to = new PointLatLng(10.981897, -74.792719);
var result = await System.Threading.Tasks.Task.Run(
    () => google.GetRoute(from, to, false, false, 15));

if (result != null && result.Status == RouteStatusCode.OK && result.Points.Count > 1)
{
    var routes = new GMapOverlay("routes");
    routes.Routes.Add(new GMapRoute(result.Points, "Barranquilla route"));
    map.Overlays.Add(routes);
}
```

## Select a cache mode

Set `GMaps.Instance.Mode` before loading the map. The mode is shared by all controls in the process.

| Mode | Use |
| --- | --- |
| `AccessMode.ServerAndCache` | Use cached tiles where available and fetch missing tiles for providers that support the persistent cache. |
| `AccessMode.ServerOnly` | Skip the persistent tile cache while requesting tiles online. |
| `AccessMode.CacheOnly` | Use available cached tiles without requesting them from the provider. |

Use a writable directory for a control's `CacheLocation` if you need to override the default. Only download regions for offline use when the source permits it. A raster MBTiles file you are licensed to use can be opened with `MBTilesMapProvider.Instance.Open(path)`. Check the returned value before assigning the provider to a map.

For provider-specific cache behavior and attribution, see [Configuring map providers](Configuring-Map-Providers#map-layers-and-credentials).

## Use the map in LINQPad 5

Use `DumpMarkers` or `DumpRoute` to display map data in a LINQPad result pane. To share one map, pass the same panel name. When referencing build DLLs directly, set SQLite's `PreLoadSQLite_BaseDirectory` to the directory containing the `x86` and `x64` folders with `SQLite.Interop.dll` before creating the map control.
