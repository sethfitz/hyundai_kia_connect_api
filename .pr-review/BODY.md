<!-- Proposed body for the UPSTREAM PR to Hyundai-Kia-Connect/hyundai_kia_connect_api.
     Comment on any line. This file lives only on the review branch and never reaches upstream. -->

## Problem

The Hyundai USA path sources `ev_charging_power` from `vehicleStatus.evStatus.batteryStndChrgPower`, which is *standard* (AC) charge power. It holds the AC rate throughout a DC fast charge, so a Hyundai USA vehicle never observes one — the field is flat across the single event it is being read for.

`realTimePower` sits beside it in the same `evStatus` object and carries the instantaneous rate for both AC and DC charging. It is already the source used by `KiaUvoApiUSA` and by `ApiImplType1` (the CCS2 path) for this same attribute, so this makes the Hyundai USA path agree with its siblings rather than introducing a new field.

## Idle behaviour

`realTimePower` is absent while the vehicle is idle, so `ev_charging_power` is `None` there rather than the stale AC value `batteryStndChrgPower` would report. This matches `KiaUvoApiUSA`, which reads `realTimePower` directly with no fallback.

## Tests

- `test_bluelink_dc_charging_power_reads_real_time_power` — the regression gate. A payload where the two fields deliberately differ; it asserts `58.7` (`realTimePower`) rather than `10.9` (the AC ceiling), so it fails on `master` for the right reason rather than a rounding difference.
- `test_bluelink_charging_power_none_when_real_time_power_absent` — the idle path returns `None`.
- The parametrized `test_ev_charging_power` and the Hyundai USA vehicle snapshot are updated so the idle fixture expects `None`.
