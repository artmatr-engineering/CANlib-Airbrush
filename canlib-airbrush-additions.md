# CANlib Porting Summary (Local `3.6-dev` Delta)

This document summarizes the code delta between:

- Base: `duet3d/CANlib` `3.6-dev` at `5a334c8`
- Local branch: `3.6-dev` at `653afeb`

Use this to re-apply the same behavior on newer upstream CANlib revisions.

## Scope

- Ahead/behind vs `duet3d/3.6-dev`: local ahead by 2, behind by 0
- 2 modified files
- 3 insertions, 1 deletion

Files changed:

1. `.gitignore`
2. `src/CanMessageFormats.h`

## High-Level Intent

The local delta does two things:

1. Ignore macOS `.DS_Store` files in git.
2. Extend closed-loop driver status CAN payload with raw encoder angle, while reducing closed-loop entries per message so payload size still fits.

## Commit Context

Local-only commits compared to `duet3d/3.6-dev`:

1. `fb20fca` Add `.DS_Store` to gitignore
2. `653afeb` OM changes added but not yet visible in DWC

## File-by-File Porting Instructions

### 1) `.gitignore`

Change:

- Add `**/.DS_Store`

Porting note:

- Safe to apply unchanged on any branch.

### 2) `src/CanMessageFormats.h`

In `CanMessageDriversStatus` / `ClosedLoopStatus` data:

1. Add field:
   - `float16_t encoderAngleDegrees;`
2. Keep existing closed-loop telemetry fields (`avg/max current`, `rms/max abs error`) unchanged.

In the union storage sizing:

1. Change closed-loop array count:
   - from `closedLoopData[5]`
   - to `closedLoopData[3]`

Behavioral intent:

- Add raw encoder angle (degrees, typically 0..360) to each closed-loop driver status record.
- Avoid increasing overall CAN message size by reducing maximum closed-loop records packed into one message.

Porting to newer code:

1. Find the current CAN message struct that corresponds to driver closed-loop status.
2. Add `encoderAngleDegrees` in the packed closed-loop payload struct.
3. Recalculate or adjust packed counts/sizing constraints so the message remains within CAN FD payload limits used by your firmware path.
4. If upstream now handles this with different packing rules or variable-length payloads, preserve upstream packing strategy and only carry over the new semantic field.

## Validation Checklist

1. Build CANlib targets successfully after struct changes.
2. Verify sender and receiver agree on struct layout (no mismatch across repos).
3. Confirm raw encoder angle arrives correctly in consumers (e.g. RepRapFirmware side parsing).
4. Confirm no CAN payload overrun/regression due to the added field.
5. If closed-loop systems with more than 3 drivers are used, verify multi-message handling still works as expected.

## Conflict Hotspots on Newer Upstream

Expect merge conflicts around:

1. `CanMessageDriversStatus` layout and packing directives.
2. Any constants or helper methods that compute payload length.
3. Closed-loop driver count assumptions in sender/receiver code.

Search anchors:

1. `CanMessageDriversStatus`
2. `ClosedLoopStatus`
3. `closedLoopData`
4. `GetActualDataLength`
5. `encoderAngleDegrees`

## Notes

- This summary is based on committed delta only (`duet3d/3.6-dev..HEAD`) in `CANlib`.
- Working-tree mode-only changes (if present in your checkout) are intentionally excluded from this functional summary.