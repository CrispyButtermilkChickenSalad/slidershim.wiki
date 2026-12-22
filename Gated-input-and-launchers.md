# Gated input and launchers

v0.6.5 is an experimental prerelease. It adds default-off host keyboard
emulation, configured-game detection, timed testing, game launch buttons and
vendor HID air input. It has not been physically accepted, and the earlier
occasional stutter remains unresolved.

## Configure and launch

Preserve the working slider port (COM4 in the tested installation), output
layout, Chunithm LED pipe and cabinet serial COM8 lighting route.

Under **Configured Games**, enter a name, the absolute path of the actual game
`.exe` image, and its existing `.exe`/`.bat`/`.cmd` launch path. The two paths
can differ. **Apply** before launch. Keyboard output becomes active when that
exact executable is running, including when launched elsewhere. Matching is
not by basename or only by processes launched from SliderShim.

The watcher polls every 500 ms and expires permission after one second without
refreshing. Last configured game exit releases host-generated keys. No game
configuration, input bindings, lighting flags or services are rewritten.

**Open Airslider** opens the configured existing external Airslider executable.
Its menu, diagnostics and UMIGURI lighting journal remain in Airslider. Direct
game buttons do not reproduce that journal; use the existing Airslider launch
path when its lighting handoff is required. Launch scripts retain their own
startup behavior.

## Test and stop

**Test keyboard output (10s)** emits real mapped keys to the focused application.
Use a safe test window. The grant expires without UI polling and stops earlier
on **Stop test**, Hide/window close, Apply or Quit. Tests are not saved or
automatically renewed. Stop test does not disable a still-running configured game.

A separate same-executable guardian remembers owned keys before emission and
releases them on parent pipe EOF, including host crash. The host refuses output
if its guardian cannot initialize. A killed guardian or system-wide failure is
outside that protection; transmission failures are logged.

## Air input and COM8

The currently installed Pro Micro emits USB keyboard keys directly. App-only
gating cannot suppress them. Selecting a mode does not update firmware.

The new **Six-sensor vendor HID** mode requires replacement firmware without
a keyboard descriptor. It reads an independent HID interface, never COM8, so
the game keeps COM8 for cabinet/air lighting. Firmware work is maintained in
[Airslider-Ain1](https://github.com/CrispyButtermilkChickenSalad/Airslider-Ain1).
Do not use the legacy optional v0.6.4 keyboard sketch as this HID replacement.
No flashing or installation is part of this documentation.

Defaults: VID/PID `2341:8037` (decimal `9025:32823`), usage `FF60:01`. Multiple
matching interfaces fail closed until a unique USB serial is selected.
Reports are exactly `10 01 mask`, with six low sensor bits and upper bits zero,
sent periodically at roughly 30 ms without blocking CDC lighting. Bits follow
pins `4,7,5,8,6,9`. Invalid, disconnected or 250-ms-stale reports release air only.

Default air virtual keys are `191,190,222,186,221,219`: `/ . ' ; ] [` in
report order, preserving the old Pro Micro keys. Tasoller's native air order
differs. Air keys are configurable independently of the slider layout; do not
rewrite the game's already-working bindings.

Native keyboard devices, including original Openithm, bypass the host gate.
Gamepad output is unchanged. A selected mode or green status is not proof of
physical key delivery or USB enumeration.

## Local test-control interface

Named pipe: `\\.\pipe\slidershim_input_control`. It rejects remote clients.
Each connection sends one newline-terminated JSON request, receives a newline
response and closes. Requests are limited to 1024 bytes and 500 ms.

```json
{"command":"status"}
{"command":"test","expectedRevision":123}
{"command":"stop"}
```

Status returns `enabled`, `testing`, `gameActive`, `airConnected`, `revision`.
Use a fresh status revision for test. Start, Stop and context replacement advance
revision; stale requests return an `error` and cannot undo Stop or re-enable a
replaced context. Stop is unconditional. The pipe accepts no air bytes, COM
commands, keyboard events or game launches. Do not run multiple keyboard-emitting
SliderShim instances.

## Acceptance and rollback

Keep executable/configuration backups and an approved firmware rollback image.
Do not install, restart or flash without approval. Before acceptance, check
default-off and timed tests, external launches and exact-path rejection, held-key
release on game/host exit, all slider and six air presses/releases, stale air
recovery, COM8 availability, simultaneous lighting and gameplay performance.

The [full repository guide](https://github.com/CrispyButtermilkChickenSalad/slidershim/blob/main/docs/wiki/Gated-input-and-launchers.md)
includes configuration examples and the full checklist.
