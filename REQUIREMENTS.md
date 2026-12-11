# Requirements: continuwuity

## Measurement tier

MS-1 of the measurement standard (audit 2026-12-09 wave 2). One row per workspace member.

| crate | tier | why | N/A items |
|-------|------|-----|-----------|
| conduwuit | T2 | Matrix homeserver binary (control plane, not latency-critical) | none |
| conduwuit_admin | T2 | admin command surface | MS-7 (no distributed binary) |
| conduwuit_api | T2 | client/server API surface | MS-7 (no distributed binary) |
| conduwuit_build_metadata | T1 | build metadata constants only | MS-6 (no service), MS-7 (not distributed), MS-12 (no telemetry) |
| conduwuit_core | T2 | shared core types, config and logging | MS-7 (no distributed binary) |
| conduwuit_database | T2 | storage engine | MS-7 (no distributed binary) |
| conduwuit_macros | T1 | proc macros, compile-time only | MS-6 (no service), MS-7 (not distributed), MS-12 (no telemetry) |
| conduwuit_router | T2 | HTTP routing | MS-7 (no distributed binary) |
| ruminuwuity | T2 | deployment policy extensions (suspension, antispam, invite rules) | MS-7 (no distributed binary) |
| conduwuit_service | T2 | homeserver service logic | MS-7 (no distributed binary) |
| conduwuit_web | T2 | web and static surface | MS-7 (no distributed binary) |
| xtask | T1 | build tooling | MS-6 (no service), MS-7 (not distributed), MS-12 (no telemetry) |
