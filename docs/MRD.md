# Market Requirements Document: PolicyDesk

## Document Status
- **MY ANSWER:** PolicyDesk is an existing project for answering internal company policy questions from allowed documents with source citations, and drafting helpdesk tickets only after user confirmation.
- **MY ANSWER:** No user interviews, customer feedback sessions, or pilot measurements have been conducted yet. All problem claims, user pain points, benefits, and target numbers below are unverified assumptions until tested with real users.

## Problem
- **ASSUMPTION:** Employees spend unnecessary time searching through scattered or lengthy company policy documents, or repeatedly messaging HR and IT staff for straightforward rules.
- **ASSUMPTION:** Manual answers from different support staff can be slow or inconsistent from person to person.

## Target Users and Current Difficulties
| User Group | Role in PolicyDesk | Current Difficulties |
| --- | --- | --- |
| **Employee** | **MY ANSWER:** Asks policy questions and raises support tickets when needed. | **ASSUMPTION:** Searches multiple long files to find one rule and is unsure whether the answer found is current. |
| **Support Agent** | **MY ANSWER:** Handles escalated helpdesk tickets. | **ASSUMPTION:** Answers the same policy questions repeatedly every day and receives poorly routed or unclear tickets. |
| **Administrator** | **MY ANSWER:** Manages policy documents, permissions, and system monitoring. | **ASSUMPTION:** Lacks clear visibility into what employees ask, whether answers are accurate, and who updated policy documents. |

## Proposed Solution
- **MY ANSWER:** Provide a web-based policy assistant where signed-in users ask questions in plain language and receive short answers grounded only in documents their organisation and department allow them to read, with citations to the document title and section.
- **MY ANSWER:** When no readable document answers the question, PolicyDesk reports that the answer was not found and lets the user review and explicitly confirm a drafted helpdesk ticket before creating it.
- **ASSUMPTION:** Alternatives such as doing nothing, relying on basic folder search/FAQ pages, or buying an off-the-shelf tool either leave staff reading whole documents manually or introduce higher vendor cost, lock-in, or data-residency concerns.

## Expected Benefits
- **ASSUMPTION:** Faster answers for employees without waiting on HR or IT replies.
- **ASSUMPTION:** Fewer repetitive policy questions reaching support agents, with clearer ticket routing when escalation is needed.
- **ASSUMPTION:** Stronger access control, privacy masking, and auditability for administrators compared with informal chat or email answers.

## Assumptions
- **ASSUMPTION:** Employees prefer short, cited answers over reading full policy documents, and will trust cited replies enough to act on them.
- **ASSUMPTION:** Company policy documents are written clearly enough to be split into searchable sections and kept up to date by administrators.
- **ASSUMPTION:** The value of staff and support time saved is greater than the monthly hosting, AI model, and maintenance cost.
- **ASSUMPTION:** Asking at least 5 staff members the validation questions below will test whether these assumptions hold:
  1. Tell me about the last time you looked for a company rule. What did you do?
  2. How long did it take, and how did you know the answer was right?
  3. What would make you not trust an automatic answer?

## Success Measures
- **ASSUMPTION:** At least 60% of pilot questions are answered with a correct citation to a readable document.
- **ASSUMPTION:** Repeat policy questions sent to the helpdesk drop by 30% after 1 month of pilot use.
- **ASSUMPTION:** Zero answers expose text from a document the signed-in user is not permitted to read.

## Stop Conditions
- **ASSUMPTION:** Fewer than 40% of pilot questions receive correct cited answers even after 2 rounds of fixes.
- **ASSUMPTION:** Any confirmed access-control leak across organisations or restricted departments cannot be fixed and verified with automated tests.
- **ASSUMPTION:** Monthly running and support costs exceed the estimated value of staff time saved.

## Three Reasons This Idea Could Fail
1. **ASSUMPTION — Low trust due to weak citations or wrong answers:** If PolicyDesk misinterprets a policy rule, cites the wrong section, or sounds confident when uncertain, staff will stop using it and go back to messaging HR and IT directly.
2. **ASSUMPTION — Stale documents or permission mistakes:** If administrators do not keep policy files updated, or if a document is tagged with the wrong department, users could receive outdated guidance or see information they should not access.
3. **ASSUMPTION — Low adoption or poor cost-to-value ratio:** If employees ask too few questions or prefer asking coworkers anyway, the engineering, model, and maintenance effort may cost more than the time saved.
