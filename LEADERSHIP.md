# Engineering leadership in application delivery

These anonymised examples describe recurring decisions. They contain no employer data, internal code, client records or patient information.

I managed 15 direct reports and coordinated delivery across a wider group of about 30 people. My work spanned backend services, data processing and an Angular frontend. I planned sprints with engineering and QA and coordinated release readiness with user acceptance testing teams.

## 1. Covering critical work during emergency leave

During a critical delivery, the person responsible for time-sensitive work needed emergency leave. I checked which commitments depended on that person, separated the work that could wait and reviewed who had capacity to cover the urgent tasks.

**Result.** The urgent work had a new owner during the absence. Stakeholders knew which commitments were still at risk.

## 2. Deciding when to join the investigation

When a developer flagged a blocker close to a deadline, we traced where progress stopped and identified the technical issue together. I worked on the fix with them while keeping stakeholders updated.

**Result.** The team kept working towards the original date while stakeholders considered a request for more time.

## 3. Changing task ownership without prejudging performance

I first checked whether the developer needed guidance or hands-on help with the task. When another engineer could resolve an urgent issue sooner, I moved the task to that engineer.

**Result.** The team knew who owned the next action. I discussed any performance concerns privately with the original owner, including what support they needed.

## 4. Giving new developers independent work

I coached developers in their first engineering roles. On early assignments, we worked through blockers together. As they gained experience, I stepped back and asked them to identify where they needed guidance.

**Result.** New engineers progressed from guided assignments to owning individual tasks independently.

## Independent portfolio exercises

Both labs use synthetic data. The results below apply only to these exercises.

| Decision | Evidence |
| --- | --- |
| Should a model route work automatically? | [Intake evaluation](https://github.com/durgashree03-rgb/intake-platform/blob/main/OPERATIONS.md) shows the model abstained on all 12 prompts, including those needing action. I kept automatic routing disabled and retained human review. |
| Should a regional switch proceed if records changed during validation? | [Recovery exercise](https://github.com/durgashree03-rgb/regional-recovery/blob/main/RACE.md) shows why the original switch stopped in all 30 local trials. A fresh check allowed the switch after the writes finished. |
