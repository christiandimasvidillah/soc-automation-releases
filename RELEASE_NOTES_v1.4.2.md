# SOC Automation v1.4.2 — Shift Scheduler Auto-Start & Soft-Idle Signature Hotfix

## Fixes

- **Fix `START_ALL_failed:TypeError` & `SOFT_IDLE` Callbacks (`soc_automation/shift_scheduler.py`)**: Updates `_default_start_stack()` to call `stack_control.start_all(..., sync_first=True, enable_autostart=True)` (instead of `sync=True`) and aligns `_default_idle_stack()` / `_default_resume_stack()` with the real `FeatureControl.enter_idle_mode()` and `FeatureControl.resume_active_mode(fallback_profile="FULL_AUTOMATION")` methods.
- **Real-Signature Contract Regression Suite (`tests/test_v142_shift_scheduler_stack_signature.py`)**: Validates all four default Shift Scheduler callbacks against production `inspect.signature()` contracts and exercises both `HARD_STOP` and `SOFT_IDLE` tick flows.
