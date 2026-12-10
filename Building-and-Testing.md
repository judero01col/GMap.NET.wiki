Use Visual Studio on Windows to build the libraries, demos, and Core tests. Open `GMap.NET.sln` and use Visual Studio's MSBuild for all declared targets, including .NET Framework.

From Developer PowerShell for Visual Studio, build the maintained solution and run the offline tests used by CI.

```powershell
msbuild GMap.NET.sln -restore -p:Configuration=Release -p:_DisableParallelAot=true -m:1
dotnet test UnitTest/UnitTest.GMap.NET.Core/UnitTest.GMap.NET.Core.csproj -c Release -f net10.0 --filter 'TestCategory=Offline' -- RunConfiguration.TreatNoTestsAsError=true
```

The Release build keeps AOT enabled for the Android demo and serializes the Mono precompilation task to avoid the parallel compiler failure. [CI workflow](https://github.com/judero01col/GMap.NET/blob/master/.github/workflows/ci.yml)

Use `--filter 'TestCategory=Integration'` for live provider tests. To include Google and GraphHopper, set `GMAP_TEST_GOOGLE_API_KEY` and `GMAP_TEST_GRAPHHOPPER_API_KEY` in your environment.

`GMap.NET.Legacy.sln` includes the historical samples in `Testing` and the utilities in `Tools`. Some projects require older tooling, including the Silverlight build targets.
