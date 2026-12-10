Use Visual Studio on Windows to build the libraries, demos, and Core tests. Open `GMap.NET.sln` and use Visual Studio's MSBuild for all declared targets, including .NET Framework.

## Build the maintained solution and run offline tests

From Developer PowerShell for Visual Studio, run the same commands as CI.

```powershell
msbuild GMap.NET.sln -restore -p:Configuration=Release -p:_DisableParallelAot=true -m:1
dotnet test UnitTest/UnitTest.GMap.NET.Core/UnitTest.GMap.NET.Core.csproj -c Release -f net10.0 --filter 'TestCategory=Offline' -- RunConfiguration.TreatNoTestsAsError=true
```

The Release build keeps AOT enabled for the Android demo and serializes the Mono precompilation task to avoid the parallel compiler failure. [CI workflow](https://github.com/judero01col/GMap.NET/blob/master/.github/workflows/ci.yml)

## Run live provider tests

Use `--filter 'TestCategory=Integration'` for live provider tests. To include Google and GraphHopper, set `GMAP_TEST_GOOGLE_API_KEY` and `GMAP_TEST_GRAPHHOPPER_API_KEY` in your environment.

## Build historical samples

`GMap.NET.Legacy.sln` includes the historical samples in `Testing` and the utilities in `Tools`. Some projects require older tooling, including the Silverlight build targets.

## Package a release

The [publishing workflow](https://github.com/judero01col/GMap.NET/blob/master/.github/workflows/publish-nuget.yml) builds the packages once for a pushed tag such as `v2.2.6` and publishes them to NuGet.org and GitHub Packages. The tag must match `PackageVersion` in `Directory.Build.props` with a leading `v`. A manual run produces the package artifact for inspection.
