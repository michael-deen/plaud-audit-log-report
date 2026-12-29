# [Web] [Team Skills] : An incomplete security check is shown as a community-guidelines violation

## Summary
When Plaud cannot finish a skill’s security check, View reason tells the user the skill was rejected because it did not meet community guidelines. The same dialog then says “Screening couldn’t complete.” This wrongly describes a failed check as a rules violation.

## Environment
- Web, dev/test https://web.theplaud.com (backend api.staging.theplaud.com), US.
- Browser: Chrome 159.0.8154.113.
- Workspace: QA-AudioDeletion-F-Explore (ws_jsgCIGHHoY).
- Member: qa-test-us-eh3aq6c9, user ID 638023b8afe34abea464e118e36a790f.
- Owner acting as admin: qa-test-us-cwj0ty2o, user ID 6024491e8bb34801aa27c7dcb6a15ef3.

## Steps
1. Open a skill whose security check could not finish. The page shows “The automated check didn’t finish. Publish again to retry.”
2. Select View reason.
3. Read the dialog title and explanation.

## Expected
The dialog says the check could not finish and asks the user to try publishing again. It does not say the skill violated community guidelines.

Documented requirement: [TEA-3446 — What to build, item 2, and Acceptance](https://linear.app/plaud/issue/TEA-3446/fe-show-automated-screening-results-on-the-authors-team-skill-page) says an unfinished scan is not a violation. It must ask the author to publish again and must not use review-failed wording.

## Actual
The dialog is titled “Submission rejected” and says the submission did not meet community guidelines. Under that explanation, it quotes “Screening couldn’t complete. Please try publishing again.” The banner and notification email describe an incomplete check, not a confirmed violation.

Reproduced with the member’s repaired skill and the admin’s Auto-assign submission in Workspace F on December 29, 2026. The admin failure was recorded at 1:43:34 PM PST.

![Incomplete check described as a guidelines rejection](https://michael-deen.github.io/plaud-audit-log-report/team-skills-dev-20261229/TS-027-screening.png)

[Regression report](https://michael-deen.github.io/plaud-audit-log-report/team-skills-dev-20261229/)

[Linear issue TEA-4497](https://linear.app/plaud/issue/TEA-4497) · Parent: TEA-4459 · Status: Planning

The supplied S-ok and S-wd samples also could not finish the security check. The fixed S-fix-prime ZIP showed the same error on December 29, 2026, at 2:29:32 PM PST; the Version 2 recap sample did too at 2:29:43 PM PST. Both were submitted as new QA skills in Workspace F.

[Video: reopen the failed fixed sample and view its reason](https://michael-deen.github.io/plaud-audit-log-report/team-skills-dev-20261229/fixed-sample-security-check.mp4)
