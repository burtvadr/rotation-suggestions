# Upstream proposal draft

This is a draft for an upstream issue/RFC and a later merge request. The
repository and demo links are set; confirm the target repository with a
maintainer before posting.

## Recommended path

1. Open an issue/RFC in `plasma/kdeplasma-addons` first. This is a new UX;
   the KScreen/Wayland path has one confirmed 2-in-1 test.
2. Ask whether the suggestion belongs in `kdeplasma-addons` or should be
   integrated into KScreen/KWin instead.
3. Publish a public fork/branch, add a small test for `RotationMapping`, and
   attach the front-end demo.
4. Open one **Draft** MR with two independent commits: the suggestion tray item
   first, the Auto-rotate tray item second. Lead with the suggestion, and
   state clearly that the toggle commit can be split out or dropped.
5. Treat splitting as the fallback, not the opening offer. The toggle is a
   quick-access entry point for the same policy, like the Display
   Configuration tray item next to the Display & Monitor KCM. Keep the first
   MR focused on the shared UI code and the KScreen backend.

## Issue / RFC

### Title

Rotation suggestion tray item for 2-in-1 devices

### Body

```markdown
## Problem

On 2-in-1 laptops and tablets running Plasma Wayland, automatic rotation can be
off. When the device is physically rotated, the screen stays in the old
orientation until the user opens Display and Monitor settings or runs
`kscreen-doctor`. That is a lot of friction for a common action.

Users have requested this before:

- https://www.reddit.com/r/kde/comments/1jxo0fa/autorotate_lock/
- https://www.reddit.com/r/kde/comments/1dg1eqq/is_there_a_way_to_unlock_screen_rotation_via/

## Proposal

Add a small `Active` tray item that appears in the tray bar, next to the clock,
only when:

- automatic rotation is off,
- the device orientation changes,
- the session has a usable accelerometer and one enabled output.

It shows a single rotate suggestion for 8 seconds. Clicking it applies the
matching rotation through KScreen. If the user does nothing, it disappears. It
does not continuously animate or poll, and it does not occupy a permanent panel
slot.

The suggestion claims `iio-sensor-proxy` only while automatic rotation is off,
and only appears when the sensor is available and claimed. The `Passive`
Auto-rotate tray item turns automatic rotation on or off, and is hidden when no
accelerometer is available. It is a quick-access entry point for the same
`AutoRotatePolicy`, like the existing Display Configuration tray item next to
the Display & Monitor KCM. It does not add a second mechanism.

## Relationship to existing upstream work

Plasma 6.7 already exposes `AutoRotatePolicy` through `kscreen-doctor`. These
tray items use the same libkscreen API (`GetConfigOperation` /
`SetConfigOperation`); they do not edit private configuration files or
reimplement auto-rotation. The new part is the orientation-change suggestion
UX and the tray quick toggle. Plasma already provides multiple entry points
for display configuration, so a tray toggle is a convenience UI, not a second
mechanism.

## Implementation

- Shared QML UI with a small C++ QML plugin for sensor and KScreen integration.
- Uses KScreen `AutoRotatePolicy` and `SetConfigOperation`.
- KWin handles touch-input mapping on Wayland.
- A small unit test covers the orientation-to-rotation mapping.
- No new build dependency beyond libkscreen 6.7, already required by Plasma
  6.7. The sensor is read through the existing `iio-sensor-proxy` D-Bus service.

## Testing

- Builds against Plasma 6.7.5 / libkscreen 6.7.5 on Fedora 44 and against
  libkscreen 6.8.4 on Arch Linux.
- A unit test covers the orientation-to-rotation mapping.
- The KScreen/Wayland runtime path is confirmed on a Lenovo ThinkPad X1 Yoga
  Gen 8 with Plasma 6.7.5 and KWin Wayland. The downstream Fedora L4T/X11
  backend on a Nintendo Switch is not part of this proposal.
- Testing on Plasma 6.8 and other 2-in-1 hardware would be very welcome.

The recordings below show the front-end UI/UX only and were recorded on the
downstream L4T/X11 test device, not on the Wayland test device.

## Demo

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/burtvadr/rotation-suggestions/main/media/demo/rotation%20suggestions%20tray.gif" width="360" alt="Rotation Suggestion appears in the tray bar"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/burtvadr/rotation-suggestions/main/media/demo/rotation%20suggestions%20tray%20click.gif" width="360" alt="Clicking the suggestion rotates the screen"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/burtvadr/rotation-suggestions/main/media/demo/auto-rotate%20tray%20popup.gif" width="360" alt="Auto-rotate in Status and Notifications"></td>
  </tr>
  <tr>
    <td align="center"><strong>Suggestion appears</strong></td>
    <td align="center"><strong>Click to rotate</strong></td>
    <td align="center"><strong>Auto-rotate</strong></td>
  </tr>
</table>

Front-end preview only, recorded on the downstream L4T/X11 test device.

## Open questions

- Should this live in `kdeplasma-addons`, or should the suggestion be
  integrated into KScreen/KWin?
- The Auto-rotate tray item is in a separate commit and can be split into a
  follow-up if preferred. It is a quick-access UI for the same policy, not a
  second mechanism.
- The 8-second timeout and tray-bar ordering are open to tuning.
- The suggestion uses `ApplicationStatus`, the earliest normal tray category,
  so it normally sorts first. It is not a perfect semantic fit. If reviewers
  prefer `SystemServices`, it will move later in the tray; the category is a
  one-line change.

## Why a tray item

The suggestion is deliberately an `Active` tray item, not a standalone panel
applet. A panel applet would remain visible in panel edit mode and its
hide/reappear behavior across panel customization is unreliable. The tray item
appears in the tray bar only while a suggestion exists and hides afterward.

## Credits

This would not have been this simple without Plasma Mobile. It had already put
the rotation and sensor pieces together in Plasma, and its native mobile design
was the reference for this design. Thank you to the Plasma Mobile contributors.

The underlying `AutoRotatePolicy` API comes from libkscreen MR !291 by Amit
Chaudhari. Thank you to Amit and the KScreen reviewers.
```

## Merge request

### Title

```text
Draft: applets: add rotation suggestion and auto-rotate tray items
```

### Body

```markdown
This adds two small tray items for the same KScreen `AutoRotatePolicy`.

1. **Rotation Suggestion** — an `Active` tray item that appears in the tray
   bar only when the device orientation changes while automatic rotation is
   off. The suggestion is shown for 8 seconds and applies the matching
   rotation through KScreen when clicked. It does not occupy a permanent panel
   slot.
2. **Auto-rotate** — a `Passive` tray item that turns automatic rotation on or
   off. It is a quick-access entry point for the same policy, like the
   Display Configuration tray item next to the Display & Monitor KCM. The
   `Passive` placement is deliberate: it is the desktop quick-settings surface
   for the same policy, like Windows Quick Settings or Plasma Mobile's screen
   rotation quick setting. It does not add a second mechanism.

The suggestion claims `iio-sensor-proxy` only while needed, and only appears
when the sensor is available and claimed and automatic rotation is off. The
Auto-rotate tray item is hidden when no accelerometer is available. Both use
the existing `AutoRotatePolicy` / `SetConfigOperation` API and do not
reimplement auto-rotation or touch mapping.

The second commit is independent and can be split into a follow-up MR or
dropped if reviewers prefer. The MR contains only the KScreen backend.

This is a draft pending maintainer feedback on the approach and placement.

## Testing

- Build: Plasma 6.7.5 / libkscreen 6.7.5 on Fedora 44; libkscreen 6.8.4 on
  Arch Linux.
- Unit test: orientation-to-rotation mapping.
- KScreen/Wayland runtime: tested on a Lenovo ThinkPad X1 Yoga Gen 8 with
  Plasma 6.7.5 and KWin Wayland.
- Demo: [front-end recordings](https://github.com/burtvadr/rotation-suggestions/blob/main/media/README.md#demo)
  — front-end UI/UX only, recorded on the L4T/X11 device.

## Notes

- Uses no private configuration files. The only new build dependency is
  libkscreen 6.7; the sensor is read through `iio-sensor-proxy`. The code also
  builds against 6.8, where the feature query was removed.
- The Auto-rotate tray item is a quick-access UI, not a second mechanism. Its
  `Passive` placement follows Plasma Mobile's screen rotation quick setting by
  Devin Lin.
- The suggestion uses the earliest normal tray category so it normally appears
  first; open to changing it to `SystemServices` if reviewers prefer.
- Happy to split the two commits if that is easier to review.
```

## Split fallback

The suggestion remains the first MR; retitle it to
`Draft: applets/rotationsuggestion: add rotation suggestion tray item` and use
this as the follow-up.

### Title

```text
Draft: applets/screenrotation: add auto-rotate tray item
```

### Body

```markdown
This adds a passive tray item that turns automatic rotation on or off. It uses
the same KScreen `AutoRotatePolicy` as the Display & Monitor KCM and
`kscreen-doctor`; it does not add a second mechanism.

The item is a quick-access UI, like the existing Display Configuration tray
item next to the Display & Monitor KCM. It hides itself when no accelerometer
is available.

This is a follow-up to the rotation suggestion tray item. It can be reviewed
independently.
```

## Demo caption

```text
Front-end preview only, recorded on the downstream L4T/X11 test device.
```

## Before posting

- [ ] Confirm the target repository with a maintainer.
- [x] Publish a public repository and branch.
- [x] Add a small unit test for `RotationMapping`.
- [x] Add the demo link and keep the front-end-only disclaimer.
- [x] Confirm the KScreen/Wayland path on sensor-equipped hardware.
- [ ] Keep the MR in Draft until maintainer feedback.
- [ ] Do not include downstream device code or packaging in the upstream MR.
- [ ] Keep the Auto-rotate tray item as a separate commit so it can be split out.
- [ ] If reviewers ask to split, do it immediately; that is the intended
      fallback.
- [ ] If the Auto-rotate item is rejected, keep the suggestion MR alive; do not
      make it conditional on the other item.
