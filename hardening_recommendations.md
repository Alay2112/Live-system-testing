# Hardening Recommendations

## Gurukul Frontend
- Start study timer only after successful authentication.
- Fix account deletion flow.
- Add forgot-password and change-password options.
- Enforce stronger password policy (symbols, length rules).
- Convert Reflect refresh into partial component reload.
- Add visibility toggle for password field.

These are guardrail-level improvements (no feature expansion).


## EMS Frontend

- Add loading indicators for all create/update actions.
- Add request debouncing / disable submit during in-flight requests.
- Fix premature search triggering to allow full input.
- Restore redirect to “My Lessons” after lesson creation.
- Repair “My Students” refresh.
- Handle 4xx API responses gracefully in Create School flow and prevent React crash.
- Resolve create parent flow and improve error messaging.
- Repair parent–student link deletion.
- Prevent duplicate creation in subjects, holidays, and announcements.
- Optimize DB-heavy endpoints and add skeleton loaders.