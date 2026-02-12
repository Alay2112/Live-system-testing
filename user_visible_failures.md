# User Visible Failures 

## Gurukul Frontend

- Study timing begins before user login, causing inaccurate tracking.
- Account deletion feature does not function.
- Reflect refresh reloads full section instead of targeted component/part.

All other flows provided expected UI feedback.


## EMS Frontend

- Noticeable page load delay under normal network(~2s) and Slow 3G conditions(~4s).
- Search bars trigger prematurely and prevent full-name input.
- Lesson creation does not redirect to “My Lessons” after creating new lession.
- “My Students” refresh button non-functional.
- Create School action results in blank screen due to frontend crash.
- Create parent action fails with unclear error message.
- Parent–student link deletion not working.
- Duplicate records created when submit buttons are spammed (subjects, holidays, announcements).