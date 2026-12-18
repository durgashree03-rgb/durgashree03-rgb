# Durga Rajan

I lead application delivery and work with Python APIs, cloud infrastructure and AI-assisted document workflows. Based in Bengaluru and open to international opportunities.

My 12 years of professional experience include 8+ years from IBM onwards and 1 year and 4 months as a Technical Lead. At Zyter TruCare, I managed 15 direct reports and had delivery responsibility across a wider team of approximately 30 people.

## How I led delivery at Zyter

I managed coverage when emergency leave affected critical deliveries. When work stalled, I identified technical blockers and worked alongside developers to resolve them. I kept stakeholders informed about delivery risks while working toward committed deadlines.

I reassigned critical tasks when needed and discussed individual performance concerns privately. I also mentored early-career developers toward independent task ownership.

[Read four anonymised leadership case studies](https://github.com/durgashree03-rgb/durgashree03-rgb/blob/main/LEADERSHIP.md)

## Two decisions you can reproduce

| Decision | What to inspect |
| --- | --- |
| [Can we trust the intake numbers?](https://github.com/durgashree03-rgb/intake-platform) | A synthetic referral arrives twice. The FastAPI service retrieves review rules and a human checks the draft. Replay a data batch and watch the service respond when the model times out. [Measurements and incident drill](https://github.com/durgashree03-rgb/intake-platform/blob/main/OPERATIONS.md) · [Extraction misses](https://github.com/durgashree03-rgb/intake-platform/blob/main/EVALUATION.md) · [CI](https://github.com/durgashree03-rgb/intake-platform/actions) |
| [When is it safe to switch regions?](https://github.com/durgashree03-rgb/regional-recovery) | A backup may be complete and already too old. Try stale data, a corrupt page and two operators making competing changes. [Restore benchmark](https://github.com/durgashree03-rgb/regional-recovery/blob/main/RESTORE.md) · [Recovery design](https://github.com/durgashree03-rgb/regional-recovery/blob/main/CUTOVER.md) · [CI](https://github.com/durgashree03-rgb/regional-recovery/actions) |

## What I learned about delivery

**IBM · When stakeholder interest and launch readiness differ.** I worked with project directors on an internal initiative and received positive feedback. A wider rollout did not proceed because of security constraints. My takeaway is to agree with security and the sponsor on the evidence required for release before promising a date. In the recovery exercise, an operator can show exactly which check blocked promotion.

**Zyter TruCare · When a fast response still needs review.** My healthcare application work included authorization APIs, PostgreSQL and AI-assisted document workflows. A quick response can still leave a reviewer with missing information. In the independent example above, I measure missing fields separately from service availability and keep the final decision with a person.

## Education and project scope

iHUB DivyaSampark, IIT Roorkee issued my [Executive Post Graduate Certification in Cloud Computing and DevOps](https://tih.iitr.ac.in/certificate/intellipaat/IPTIH25050332.png) on 5 June 2025 (credential IPTIH25050332).

My Intellipaat training covered AWS, DevOps, Python and SQL. I used Docker, Jenkins, Ansible, Terraform and Kubernetes in coursework. The projects here are independent, AI-assisted demonstrations using synthetic data. I keep course submissions, employer code and business records private.
