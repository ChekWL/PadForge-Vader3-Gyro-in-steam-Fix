# SDL patch: Flydigi Vader 3 gyro

`sdl-vader3-gyro.patch` turns on the gyro and accelerometer for the Flydigi Vader 3 in D-Input mode. It changes `src/joystick/hidapi/SDL_hidapi_flydigi.c` in the SDL fork PadForge uses.

The bundled `PadForge.App/Resources/SDL3/x64/SDL3.dll` is built from this patch.

## Rebuilding SDL3.dll

The patch applies to [hifihedgehog/SDL](https://github.com/hifihedgehog/SDL) at commit `f198c2b9fcc69e956c7974075598618910560ff6`.

```powershell
git clone https://github.com/hifihedgehog/SDL.git
cd SDL
git checkout f198c2b9fcc69e956c7974075598618910560ff6
git apply path\to\patches\sdl-vader3-gyro.patch
cmake -S . -B build -A x64 -DSDL_TESTS=OFF -DSDL_EXAMPLES=OFF -DSDL_TEST_LIBRARY=OFF
cmake --build build --config Release --target SDL3-shared --parallel
```

Copy `build\Release\SDL3.dll` to `PadForge.App\Resources\SDL3\x64\SDL3.dll`, then publish PadForge:

```powershell
dotnet publish -c Release PadForge.App/PadForge.App.csproj
```
