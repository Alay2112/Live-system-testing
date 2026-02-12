# Live Failure Matrix 

## Gurukul Frontend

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


## EMS Frontend

| Scenario | Action | Observed Behavior | User Impact | Severity |
|----------|--------|------------------|-------------|----------|
| Page load (normal) | Navigate EMS pages | Pages load ~2s (console 1–2.5s) | Slight delay but usable | Acceptable |
| Page load (Slow 3G) | Throttle to 3G | Pages load ~4s | Noticeable delay on poor networks | Medium |
| DB-driven pages | Access data-heavy views | Higher latency during DB fetch | Slower UX | Medium |
| Global search | Type full name in search | Search triggers on first character, prevents full input | Inaccurate / difficult searching | Medium |
| Super Admin – Create Admin | Click create admin | No loading indicator shown | Unclear action feedback | Medium |
| Super Admin – Create Admin | Spam create button | Multiple requests sent | multiple toast messages shown | Medium |
| Super Admin – Create School | Click create school | API returns 422, React throws Minified Error #31, blank page shown | School creation blocked, UI crashes | High |
| Teacher – Create Lesson | Create lesson | No redirect to “My Lessons” | Workflow confusion | Medium |
| Teacher – My Students | Click refresh | Refresh non-functional | Cannot manually refresh data | Medium |
| School Admin – Teachers Search | Search teachers | Same early-trigger search issue | Hard to locate teachers | Medium |
| School Admin – Add Subject | Spam submit | Multiple requests processed | Duplicate subjects created | High |
| School Admin – Update Subject | Spam update | Multiple requests sent | Data inconsistency risk | High |
| School Admin – Timetable Slot | Spam submit | Multiple requests sent (only one slot saved) | Backend stress | Medium |
| School Admin – Create Parent | Click create | Non-functional (toast shows [object Object]) | Parent creation blocked | High |
| Parent–Student Links | Delete link | Shows “Link not found” | Unable to manage links | High |
| Holiday/Event Creation | Spam submit | Multiple duplicate holidays created | Data duplication | High |
| Announcement Creation | Spam submit | Multiple duplicate announcements created | Data duplication | High |