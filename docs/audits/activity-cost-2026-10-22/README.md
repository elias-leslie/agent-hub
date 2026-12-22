# Measuring administrative work

The Activity panel shows how much recorded tool time goes to administration and coordination. An operator can move from a repeated tool family to related projects and sessions. Time spent waiting stays separate.

## Reading the numbers

Tool calls can overlap, so adding family durations can double count time. Missing durations remain unknown. Activity shares describe the measured sample. They cannot tell you how much money a repeated step costs or whether removing it would improve the result.

## Reproduce the public example

- [Dashboard and phone captures](../session-efficiency-charts-2026-10-22/) show the interface with synthetic data.
- [Accounting sample](../activity-accounting-2026-10-22/) walks through the calculations.
- [Backend tests](../../../backend/tests/services/test_admin_activity_cost.py) cover the source of each measurement and its limits.
- [Interface tests](../../../frontend/src/__tests__/activity-cost.test.tsx) cover percentages, navigation, partial results and unavailable data.

The public example uses fixtures so that project names, session identifiers and live usage stay private.
