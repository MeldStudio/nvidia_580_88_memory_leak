# Memory Leak Reproduction Project (nvEncRegisterResource / nvEncUnregisterResource)

## To Build:
Download agility and ffmpeg 4.4.4.6 and stick them in this folder matching the git ignore folder names.

Agility can be downloaded via poiwershell with:
```
Invoke-WebRequest -Uri https://www.nuget.org/api/v2/package/Microsoft.Direct3D.D3D12/1.616.1 -OutFile agility.zip
```

FFmpeg can be downloaded from:
https://github.com/BtbN/FFmpeg-Builds/releases/download/autobuild-2023-09-30-12-56/ffmpeg-n4.4.4-6-gd5fa6e3a91-win64-lgpl-shared-4.4.zip

### Configure cmake

First create a `build` directory in this samples directory.

Then `cd` into the `build` directory.

Then run the following cmake command from the `build` directory in windows command prompt *after* updating the paths to your system for the cmake variables in the command:
```
cmake -G"Visual Studio 16 2019" -A"x64" -DCMAKE_BUILD_TYPE=Release -DSKIP_GL_DEPENDENCY=TRUE -DFFMPEG_DIR="Q:/dev/Video_Codec_SDK_12.2.72/Samples/ffmpeg-n4.4.4-6-gd5fa6e3a91-win64-lgpl-shared-4.4" -DAGILITY_SDK_BIN="Q:/dev/Video_Codec_SDK_12.2.72/Samples/agility/build/native/bin/x64" -DAGILITY_SDK_VER="1.616.1" -DCMAKE_INSTALL_PREFIX=. ..
```

### Open the decode project

1. Open Visual Studio 2019
2. Select "Open project or solution" and open the `Samples/build/AppEncode/AppEncD3D12/AppEncD3D12.sln`
3. Right click the `AppEncD3D12` project and select `Set as Startup Project`

### Generate a test BGRA input sequence

To generate a test file:
```
./ffmpeg.exe -f lavfi -i testsrc2=size=1280x720:rate=60:duration=300 -pix_fmt bgra -f rawvideo output_bgra.raw
```

### Setup project cli argments

Right click the `AppEncD3D12` project and go to `Configuration Properties -> Debugging` and set the `Command Arguments` to:
```
-i "<path to your test input file>/output_bgra.raw" -o "<output path>/output_bgra.h264" -s 1280x720
```

### Build and Run the project

You should see the application enter an infinite loop of registering and unregistering resources and procress memory begin to
climb if using the 580.88 driver