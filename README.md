# MotionBuilder Live Link

A MotionBuilder device plugin that streams characters, skeletons, cameras, lights and props from MotionBuilder to Unreal Engine over Live Link, with timecode.

Epic's user documentation: [Connecting Live Link to MotionBuilder](https://docs.unrealengine.com/en-US/Engine/Animation/LiveLinkPlugin/ConnectingLiveLinktoMobu/index.html).

Supported MotionBuilder versions: 2016, 2017, 2018, 2019, 2020, 2022, 2023, 2024, 2025 and 2026. There is no 2021 target. Build files for every version live in `Source/MobuLiveLinkPlugin<year>.{Build,Target}.cs`.

## What it streams

Add objects to the device's stream list in MotionBuilder. Each object gets a Live Link subject, named after the object by default and renamable in the device UI, and a streaming mode:

| MotionBuilder object | Modes | Live Link role |
| --- | --- | --- |
| Model / null / prop | Root Only, Locators, Full Hierarchy | Transform, or Animation for hierarchies |
| Skeleton root | Root Only, Full Hierarchy, Skeleton Hierarchy | Animation |
| Camera | Root Only, Camera, Full Hierarchy | Camera (FOV, aspect ratio, focal length, projection, film back, focus distance) |
| Light | Root Only, Light, Full Hierarchy | Light (intensity, colour, spot cone angles) |
| Active editor camera | toggle in the device settings | Camera |

Custom animatable properties can be sent as Live Link curves, toggled per subject.

Device settings:

* **Provider name**: the source name shown in Unreal's Live Link window.
* **Sample rate**: 30, 50, 60, 100 or 120 Hz, or *Before Render* (once per viewport refresh).
* **Timecode**: *Local* (scene time), *System* (PC clock) or *Reference* (incoming LTC/reference time).
* **Unicast endpoint** and **static endpoints**: for streaming to Unreal on other machines.

Everything above, including the stream list, is saved in the FBX file.

## Building

Requires Windows, Visual Studio 2022, Unreal Engine **source** (from [GitHub](https://github.com/EpicGames/UnrealEngine)), and the MotionBuilder version you are targeting, which supplies the OpenReality SDK.

1. Copy this repository into the engine as `Engine/Source/Programs/MobuLiveLink`. The folder name matters: the target files find `Resources/` through it.
2. If MotionBuilder is not installed in `C:\Program Files\Autodesk\MotionBuilder <year>`, set `UE_MOTIONBUILDER<year>_INSTALLATIONFOLDER`, for example `UE_MOTIONBUILDER2026_INSTALLATIONFOLDER=D:\Autodesk\MotionBuilder 2026`. Build machines can set `UE_SDKS_ROOT` instead, with the SDK at `HostWin64\Win64\MotionBuilder\<year>`.
3. Run `GenerateProjectFiles.bat` at the engine root.
4. In `UE5.sln`, build the `MobuLiveLinkPlugin<year>` target (Development, Win64). From the command line:

   ```bat
   Engine\Build\BatchFiles\Build.bat MobuLiveLinkPlugin2026 Win64 Development
   ```

5. The plugin, its resources and the TBB DLLs it needs are copied to `Engine\Binaries\Win64\MotionBuilder\<year>\`.

MotionBuilder 2017 needs a small fix to an SDK header. See the comment in `Source/MobuLiveLinkPlugin2017.Build.cs`.

## Installing

Copy the contents of `Engine\Binaries\Win64\MotionBuilder\<year>\` into MotionBuilder's plugin folder (`<MotionBuilder>\bin\x64\plugins`). Alternatively, add that folder under *Settings → Preferences → SDK → Additional Plugin Path*, which is easier to share from a network path in a studio. Restart MotionBuilder. The device appears under *Devices* in the Asset Browser. Drag it into the scene and tick *Online*.

In Unreal, enable the Live Link plugin, open *Window → Virtual Production → Live Link*, and add the MotionBuilder source under *Message Bus Source*.

## Using it in a studio

MotionBuilder usually runs next to other Live Link providers: mocap solvers, face capture, virtual cameras and take playback. Those can be built on the [Unreal Live Link C Interface](https://github.com/ue4plugins/UnrealLiveLinkCInterface), which streams over the same Message Bus protocol.

The C Interface repository's `docs/STUDIO_PIPELINE.md` covers a whole studio setup with MotionBuilder: build order, multi-machine networking, provider and subject naming, timecode and genlock, recording and troubleshooting. Points specific to MotionBuilder:

* **Build against the stage's Unreal version.** Build the plugin from the same engine version the stage runs.
* **Use Reference timecode on stage.** Set the device's timecode to *Reference* when house LTC reaches MotionBuilder. Then set the Unreal source's evaluation mode to *Timecode*, so that MotionBuilder subjects line up with other providers.
* **Prefer a fixed sample rate.** Use a fixed rate (60 Hz or higher) rather than *Before Render* when Unreal records with Take Recorder. A fixed rate gives evenly spaced samples whatever the viewport load.
* **Save endpoints in the template scene.** Endpoints are stored in the FBX, so a stage template scene can carry the correct unicast and static endpoints for every artist.
* **Keep subject names stable.** Unreal Live Link presets and Animation Blueprints refer to subjects by name. Rename subjects in the device UI rather than renaming scene objects shortly before a shoot.

## Changes

* Opening an FBX saved with a 30 Hz sample rate restored the default rate instead. The first entry of the sample-rate list was skipped on load.
