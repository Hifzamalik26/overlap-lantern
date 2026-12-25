# Overlap Lantern

A local-first meeting overlap planner for people working across time zones. Find candidate starts that fit every person's working hours and inspect the corresponding local times.


## Get started
Download the repository and open `index.html` in a modern browser with JavaScript enabled. Choose a UTC start date, a search window of 1–7 days, and a duration of 30–120 minutes. Add people with IANA time zones, working days and hours, then select **Find overlap**. Review local times before scheduling.

The page saves and sends no data. It scans UTC minutes against each person's local schedule and offers quarter-hour starts when the full duration fits. Browser time-zone data is used, including clock changes, so results may change with data updates.

**Tests and limits:** Select **Run self-tests** in the footer and inspect the results. This planning aid searches whole UTC days, including past hours. It models one shift per working day, not overnight shifts, holidays, exceptions or calendar events. Verify important meetings with participants. Bug reports and improvements are welcome; include a reproducible example without private schedules. Licensed under [MIT](LICENSE).
