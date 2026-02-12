# Operational Readiness Notes 

## Gurukul Frontend

Observations:

- All the buttons and features are working as expected.
- Application remains stable under normal and throttled networks.
- Average response ~600ms (normal), ~2s (Slow 3G).
- Session persistence working correctly.
- No UI crashes observed.
- No console errors.
- Fast Backend responses.
- Multiple rapid clicks result in single request submission

Concerns:

- Incorrect study session start logic.
- Account deletion unavailable.
- Missing password recovery/change flows.

Overall readiness: Functional but requires guardrail hardening before public demo.


## EMS Frontend

Observations:

- Application stable with no crashes.
- Teacher, Super Admin, and School Admin roles accessible.
- Average load ~2s normally and ~4s under Slow 3G.
- DB-driven pages contribute most to latency.

Concerns:

- Multiple workflows allow duplicate submissions.
- Several create/update actions lack loading feedback.
- Search usability degraded.
- Critical flows (create school, create parent, link deletion) broken.
- Create School triggers backend 422 and frontend crash, blocking school onboarding.

Overall EMS readiness: Partially stable. Requires guardrail hardening around workflows, duplicate prevention, and UX feedback before public demo.