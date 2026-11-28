Windows application manifests.

## Usage

### CMake

#### FetchContent

If you already have a CMake project, you can integrate these manifests using `FetchContent`.
Add the following to your `CMakeLists.txt`:

```cmake
include(FetchContent)

FetchContent_Declare(windows_manifests GIT_REPOSITORY https://github.com/NsPro04/.manifest.git GIT_TAG main)
FetchContent_MakeAvailable(windows_manifests)
```

Add the required manifests to your target:

```cmake
target_sources(your_target_name PRIVATE "${windows_manifests_SOURCE_DIR}/longPathAware__true.manifest")
target_sources(your_target_name PRIVATE "${windows_manifests_SOURCE_DIR}/supportedOS__win10.manifest")
```

`longPathAware__true.manifest` enables long paths.  
`supportedOS__win10.manifest` declares support for Windows 10 and newer compatible Windows versions.
