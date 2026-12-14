# KScreen / Wayland backend

This is the default backend. It uses the same display-management stack as
Plasma's own **Display and Monitor** settings.

## Requirements

- Plasma 6.7 or newer running on Wayland
- KScreen and libkscreen 6.7 or newer (6.8 is supported)
- `iio-sensor-proxy` for the accelerometer
- Build dependencies: `extra-cmake-modules`, Qt 6 development files, and
  `libkscreen` development files

## Status

The KScreen backend is runtime-tested on a Lenovo ThinkPad X1 Yoga Gen 8 with
Plasma 6.7.5 on Wayland (KWin), as reported in
[issue #1](https://github.com/burtvadr/rotation-suggestions/issues/1) and
[PR #2](https://github.com/burtvadr/rotation-suggestions/pull/2). It also
builds and passes the mapping test against libkscreen 6.8.4. The L4T backend
is runtime-tested on the Switch.

The [demo recordings](../media/README.md#demo) show the front-end UI/UX only
and were recorded on the L4T/X11 device.

## How it works

- The applet reads the display configuration with KScreen's
  `GetConfigOperation` and watches it with `ConfigMonitor`.
- The **Auto-rotate** toggle changes the primary output's
  `AutoRotatePolicy`. Turning it on uses `InTabletMode` when KScreen reports
  tablet-mode support, otherwise `Always`; turning it off uses `Never`.
- This is the same policy API that Plasma 6.7 exposes through
  `kscreen-doctor output.<OUTPUT>.autoRotatePolicy.<POLICY>`.
- The **Rotation Suggestion** is an `Active` tray item. It claims the
  accelerometer through `iio-sensor-proxy` only while automatic rotation is
  off, and appears in the tray bar only when the sensor is available and
  claimed, one output is enabled, and the orientation is known. It applies a
  manual rotation with `SetConfigOperation`.
- The **Auto-rotate** toggle is a `Passive` tray item. It hides itself when no
  accelerometer is available or no output is enabled.
- libkscreen 6.8 removed `Config::supportedFeatures()`; availability is
  inferred from the accelerometer and the enabled output. The KWin backend
  always supports automatic rotation.
- The suggestion uses `HiddenStatus` when it has nothing to show, so it does
  not occupy a permanent panel slot.
- It uses the `ApplicationStatus` tray category, the earliest normal tray
  category, so it normally sorts before persistent system and hardware icons.
  Plasma has no per-item priority flag; a category change is the only
  metadata-level way to move it first. `ApplicationStatus` is an ordering
  compromise, not a perfect semantic fit.
- KWin handles touch-input mapping when the output rotation changes on Wayland.

## Relationship to kscreen-doctor

Plasma 6.7 can already change the same policy from the command line. This
project does not reimplement that mechanism: it uses libkscreen directly and
adds the orientation-change suggestion UI and the Auto-rotate tray item. The
suggestion tray item is the part that has no direct upstream equivalent.

The KScreen KCM is the **Display & Monitor** page in System Settings. It
already exposes automatic rotation; the Auto-rotate tray item is a quick-access
entry point to the same policy, not a new mechanism. Plasma already does this
for display configuration: the Display Configuration tray item and the Display
& Monitor KCM are two entry points to the same settings.

The Auto-rotate item is intentionally `Passive`: it belongs in the tray popup,
the desktop equivalent of Windows Quick Settings or the Android and iOS quick
settings panels. Plasma Mobile already uses this placement for its
[screen rotation quick setting](https://invent.kde.org/plasma/plasma-mobile/-/tree/master/quicksettings/screenrotation)
by Devin Lin. The item is a second entry point to the same policy, not a
duplicate mechanism.

## Background and acknowledgements

This design would not have been this simple without Plasma Mobile. It had
already put the rotation and sensor pieces together in Plasma, and its native
mobile design showed how clean this could look. The Auto-rotate placement
follows Plasma Mobile's screen rotation quick setting by Devin Lin. Thank you
to Devin and the Plasma Mobile contributors.

The underlying `AutoRotatePolicy` API comes from libkscreen
[MR !291](https://invent.kde.org/plasma/libkscreen/-/merge_requests/291) by
Amit Chaudhari. Thank you to Amit and the KScreen reviewers.

Users have requested this behavior before:

- [Auto-rotate lock on a Lenovo Yoga](https://www.reddit.com/r/kde/comments/1jxo0fa/autorotate_lock/)
- [Unlock screen rotation via a command](https://www.reddit.com/r/kde/comments/1dg1eqq/is_there_a_way_to_unlock_screen_rotation_via/)

## Build

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
    -DROTATION_BACKEND=kscreen -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build
sudo cmake --install build
```

The Fedora spec is `packaging/plasma-rotation-suggestions.spec`.

## Limitations

- Runtime testing so far is one ThinkPad X1 Yoga Gen 8 report on Plasma 6.7.5.
  Testing on Plasma 6.8 and other 2-in-1 hardware is welcome.
- KScreen does not update an X11 touch transformation matrix. Use the L4T
  backend on X11 systems whose rotation script owns touch mapping.
