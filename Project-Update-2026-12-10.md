This page records the package, documentation, demo and map-provider changes reviewed on December 10, 2026.

## Package publishing and README files

- The tag `v2.2.6` triggered one GitHub Actions run that built the packages once and completed both publication jobs for NuGet.org and GitHub Packages. Manual runs produce a package artifact. [Publication workflow](https://github.com/judero01col/GMap.NET/actions/runs/48561133707)
- The six active packages received individual README files in their project folders. MSBuild was checked to include each one as `README.md` in its package. [Package folders](https://github.com/judero01col/GMap.NET/tree/master/GMap.NET)
- The discontinued `GMap.NET.Windows` metapackage project was removed from both solutions. Its README explains migration to WinForms and WPF. [Project cleanup](https://github.com/judero01col/GMap.NET/commit/616b30e)

## Wiki navigation and guides

The home page, sidebar and documentation index now group installation, platform guides, map services and building. The package table links to each active project folder, and the wiki links to the repository license.

- WinForms and WPF have separate examples for creating maps and adding markers, polygons and routes. [WinForms guide](WinForms-Guide) · [WPF guide](WPF-Guide)
- Avalonia has a guide with a XAML and C# example. The example compiled with the published package and reported one warning about legacy Windows runtime identifiers in an Avalonia dependency. [Avalonia guide](Avalonia-Guide)
- Utils has a LINQPad guide with `DumpMarkers` and `DumpRoute` examples that share a panel. The examples compiled for .NET Framework 4.8. Execution inside LINQPad remains unverified. [Utils guide](Utils-Guide)
- The Blazor guide covers Android setup, the provider selector and configuration loaded by MAUI. [Blazor guide](Blazor-Guide#android-blazor-hybrid-demo)

## Shared demo settings

WinForms, WPF, Avalonia, Blazor Web and Android use the same base `appsettings.json`. The `ProviderCredentials` class applies each provider's settings from `MapTiles`. The Android selector uses `GMapProviders` directly. Its startup loads the JSON packaged in the APK and configures the Google and Bing entries used by the demo. [Shared configuration](https://github.com/judero01col/GMap.NET/commit/f4346dd) · [Android provider selection](https://github.com/judero01col/GMap.NET/commit/1353887)

The optional `Demo/Demo.WebBlazor/appsettings.Development.json` is ignored by Git and overrides the base file per key. Desktop and Android use it in Debug when available. Blazor Web loads it in the ASP.NET Core Development environment. The former desktop `appsettings.Local.json` was retired. [Development settings](Configuring-Map-Providers#development-settings-and-precedence) · [Local configuration commit](https://github.com/judero01col/GMap.NET/commit/124c319)

Runtime checks with test values verified shared settings in the five demos and the override paths available at the time. After the desktop override changed, Debug and Release precedence was checked again with the desktop loader. The Android demo started on a Pixel 7 API 36 emulator with software rendering, and the packaged base JSON matched the shared file.

## Provider cleanup and live checks

Core removed CloudMade, the remaining Yahoo layers, Osmarender (Tiles@home) and both OpenMapSurfer layers. The demos dropped their corresponding references. The cleanup passed 9 offline tests and 19 integration tests. All 11 sampled Paris tiles from OpenStreetMap, Google, MapTiler, Mapbox, Stadia and TomTom returned raster images. [Removal commit](https://github.com/judero01col/GMap.NET/commit/5a67bd2) · [Provider test results](Configuring-Map-Providers#provider-test-results)

`LithuaniaMap` returned PNGs for all three Vilnius samples at zooms 6, 8 and 10. A subsequent check of the 16 providers still excluded by the Blazor projection filter returned a JPEG for SwissTopo. The other samples encountered DNS errors, timeouts, HTTP errors or an empty image. The official SwissTopo Web Mercator endpoint also returned a JPEG for a sample tile. [SwissTopo XYZ documentation](https://docs.geo.admin.ch/visualize-data/xyz.html)

## Blazor changes pending commit

| Change | Verification |
| --- | --- |
| LKS94 and the LKS94 relief grid | The demo built. Both Lithuania layers appeared as selectable. The demo served a valid Vilnius PNG and rejected an out-of-grid tile. The browser projection matched the Core tile indices for the samples. Visual verification and a live relief tile remain pending. |
| Yandex road-map migration | The demo builds and enables `YandexMap` with `MapTiles:YandexApiKey`. Requests use the official Tiles API with `projection=web_mercator`. The demo shows the official linked logo and disables the legacy satellite and hybrid choices. The direct official sample returned HTTP 403 with the configured credential. A successful authenticated tile remains pending. |

[Yandex Tiles API](https://yandex.com/maps-api/docs/tiles-api/index.html)
