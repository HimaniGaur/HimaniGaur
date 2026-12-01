# Personal Gym App — Project February

**Consumer fitness product · In development · Private source and preview**

## User problem

A personal workout plan needs to remain usable when time, available equipment, and daily capacity change. A completed/failed checkbox cannot capture a shortened session or a necessary recovery day. The product explores flexible adherence and replanning while keeping historical records trustworthy.

## Implemented product behavior

- Configurable plan dates, available weekdays, daily time budget, and gym availability.
- Today, Calendar, Dashboard, and Settings views in one app shell.
- Full, shortened, skipped, and recovery/rest outcomes, with session details and notes.
- A timestamp-based stopwatch, countdowns, and exercise set tracking that can survive reloads.
- Replanning previews that modify eligible future sessions while keeping logged days and original targets intact; changes require confirmation.
- Local browser storage, validated versioned JSON backup import, and JSON/CSV export.

The implementation's distinctive product choices are flexible session outcomes, explicit replan confirmation, preservation of the original baseline, and device-local fitness records. These describe the code reviewed; they do not establish superiority over other fitness applications.

## Architecture

React and TypeScript with TanStack Start, Vite, and reusable UI components. Pure modules separate fitness/calendar rules, dose calculations, adaptive planning, and timestamp-based timers. A Zod-backed storage parser validates and upgrades older backups. The UI coordinates those modules and persists records in browser localStorage.

## Current status and evidence

The private application source was inspected through its connected Lovable workspace. Core modules, storage logic, planner logic, the main tracker, settings, and timer implementation support the capabilities described here. The project includes Vitest tests for these domains; this portfolio review did not execute that private test suite or validate the complete app end to end.

AI-assisted development through Lovable is part of the project's development environment. Product rules and data boundaries are explicit in source; no runtime AI capability is claimed.

## Boundaries

Source and preview have not been published. This summary deliberately contains no workout records, body measurements, personal plan values, credentials, or private preview links. No existing private repository or project visibility was changed.

Browser-local data does not sync across devices and can be lost when browser storage is cleared. The implementation has home-screen metadata but no offline app shell, Apple Health integration, or notification service. Fitness outcomes and medical effectiveness are not validated product claims.

## Next validation

Run the private test suite, verify replanning and reload recovery in the browser, and conduct a personal usability review. A public demo would need a separately sanitized build and synthetic fixtures before publication.
