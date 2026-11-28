Windows application manifests. Add the required manifests to a target with CMake:

```cmake
target_sources(your_target_name PRIVATE longPathAware__true.manifest)
target_sources(your_target_name PRIVATE supportedOS__win10.manifest)
```

`longPathAware__true.manifest` enables long paths;  
`supportedOS__win10.manifest` declares support for Windows 10 and newer compatible Windows versions.
