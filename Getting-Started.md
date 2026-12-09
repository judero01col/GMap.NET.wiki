## Choose a package

| Application | NuGet package | Control namespace |
| --- | --- | --- |
| Windows Forms | [GMap.NET.WinForms](https://www.nuget.org/packages/GMap.NET.WinForms) | `GMap.NET.WindowsForms` |
| LINQPad and Windows Forms utilities | [GMap.NET.WinForms.Utils](https://www.nuget.org/packages/GMap.NET.WinForms.Utils) | `GMap.NET.WindowsForms.MapUtils` |
| WPF | [GMap.NET.WinPresentation](https://www.nuget.org/packages/GMap.NET.WinPresentation) | `GMap.NET.WindowsPresentation` |
| Avalonia | [GMap.NET.WinAvalonia](https://www.nuget.org/packages/GMap.NET.WinAvalonia) | `GMap.NET.Avalonia` |
| Blazor Web App (.NET 10) | [GMap.NET.WebBlazor](https://www.nuget.org/packages/GMap.NET.WebBlazor) | `GMap.NET.WebBlazor` |
| Library or console app using provider services | [GMap.NET.Core](https://www.nuget.org/packages/GMap.NET.Core) | `GMap.NET` and `GMap.NET.MapProviders` |

For example, run `dotnet add package GMap.NET.WinForms` in a Windows Forms project. The UI package pulls in Core. Check the package's Frameworks tab for the target frameworks of the version you install. If a provider is listed under **Unreleased** in the [release notes](https://github.com/judero01col/GMap.NET#release-notes), use a build that contains that provider.

For .NET 10 interactive web applications, see the [Blazor guide](Blazor-Guide). To build the libraries from source, see [Building and testing](Building-and-Testing).

## Install from NuGet

Install the NuGet package for your application from Visual Studio's Package Manager Console.

```powershell
Install-Package GMap.NET.Core
Install-Package GMap.NET.WinForms
Install-Package GMap.NET.WinForms.Utils
Install-Package GMap.NET.WinPresentation
Install-Package GMap.NET.WinAvalonia
Install-Package GMap.NET.WebBlazor
```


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

For WPF, declare `xmlns:gmap="clr-namespace:GMap.NET.WindowsPresentation;assembly=GMap.NET.WindowsPresentation"`. For Avalonia, declare `xmlns:gmap="using:GMap.NET.Avalonia"`. In either XAML file add `<gmap:GMapControl x:Name="Map" />`. After `InitializeComponent()`, set `Map.MapProvider`, `Map.Position`, `Map.MinZoom`, `Map.MaxZoom`, and `Map.Zoom`. WPF and Avalonia use their own marker types and add them through the control's `Markers` collection.

See the [WinForms, WPF, and Avalonia demos](https://github.com/judero01col/GMap.NET/tree/master/Demo) for working projects.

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

For C# examples, see [Routing and Location Services](Routing-and-Location-Services).

## Use the map in LINQPad 5

Use `DumpMarkers` or `DumpRoute` to display map data in a LINQPad result pane. To share one map, pass the same panel name. When referencing build DLLs directly, set SQLite's `PreLoadSQLite_BaseDirectory` to the directory containing the `x86` and `x64` folders with `SQLite.Interop.dll` before creating the map control.
