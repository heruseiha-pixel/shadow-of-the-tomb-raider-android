# Mali-G720 DXVK diagnostics

This is an opt-in diagnostic procedure for the DXVK 2.7.1 Android branch.
It does not change the graphics backend, driver selection, game data, saves,
or the normal release logging defaults.

## Why this is needed

The normal launcher export keeps DXVK's internal logger at `none`. The
Android runtime already supports the Android system property
`debug.sottrrecomp.env`, which is read at the beginning of `SDL_main`.
Use it to override the logger for one diagnostic run:

- `W64_LOG=1` enables the runtime's gated diagnostic callback lines.
- `DXVK_LOG_LEVEL=info` enables DXVK's info/warning log output.
- `DXVK_LOG_PATH` is already set by the app to the user directory.

## Run on the device

With Android platform-tools / ADB available and USB debugging enabled:

```sh
adb shell setprop debug.sottrrecomp.env "W64_LOG=1;DXVK_LOG_LEVEL=info"
adb shell am force-stop com.sottr.android
```

Launch the game once from the launcher and let it fail or reach the menu.
Then export the app diagnostic log using the launcher's normal Export Log
action. The export should include `runtime.log` and `stderr.log`; DXVK
also writes its own log under the configured user directory.

After collecting the log, clear the temporary override:

```sh
adb shell setprop debug.sottrrecomp.env ""
adb shell am force-stop com.sottr.android
```

## What to inspect

Look for the first DXVK lines around Vulkan initialization, especially:

- Vulkan instance creation result and enabled instance extensions.
- Physical-device enumeration count and each device name.
- Any `Skipping:` reason, unsupported extension, or missing feature.
- Device/queue creation result.
- Android surface and swapchain creation results.

Do not share game files, `.tiger` archives, saves, AOT caches, or shader
caches. The text diagnostic logs are sufficient.

## Interpretation

A `CreateDXGIFactory1` failure with `E_FAIL` is the final DXGI symptom,
not the root cause. The first preceding Vulkan/DXVK error is the useful
diagnostic. A System Vulkan failure on Mali-G720 does not prove that
PanVK works; custom PanVK must be tested separately and only if its driver
can create a Vulkan instance and enumerate the Mali adapter.
