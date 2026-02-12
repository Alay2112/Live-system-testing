# Demo Breakpoints

## Gurukul Frontend

Potential demo risks:

- Study timer starts before authentication/log in.
- Account deletion flow is showing error while deleting account.
- Password management missing (no forgot/change password).
- Full section refresh in Reflect may appear unpolished during live demo.

No critical crashes or blocking UI observed.


## EMS Frontend

Potential demo risks:

- Performance degradation under slow network (~4s on 3G).
- Create School flow crashes frontend (422 API + React error), resulting in blank screen.
- Parent creation flow non-functional.
- Parent–student link deletion broken.
- Multiple duplicate entries possible due to spammable submit buttons.
- Missing loading indicators during critical actions.
- Search usability issues.
- Workflow inconsistency after lesson creation.

These issues may disrupt live demonstrations and operational trust.