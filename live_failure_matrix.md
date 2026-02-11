# Live Failure Matrix — Gurukul Frontend

| Scenario | Action | Observed Behavior | User Impact | Severity |
|--------|--------|------------------|------------|----------|
| Study timer | Open site before login | Study timer starts before user authentication | Incorrect session tracking | Medium |
| Reflect refresh | Click refresh | Entire section reloads instead of partial refresh | UX inefficiency | Low |
| Logout + Back | Logout then press back | Does not redirect to logged-in page | Expected behavior | Acceptable |
| Account deletion | Attempt account deletion | Feature non-functional | User blocked from deleting account | High |
| Session persistence | Refresh after login | Session retained correctly | None | Acceptable |
| Network (normal) | Load dashboard | ~600ms response | None | Acceptable |
| Network (Slow 3G) | Reload & login | ~2s response | Minor delay | Acceptable |
| Password recovery | Forgot password feature missing | Password reset not possible | User permanently blocked from account access | High |

System remains usable under throttled network.