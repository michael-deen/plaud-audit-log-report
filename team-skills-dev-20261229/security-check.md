# [Web] [Team Skills] : Security checks fail and stop skills from publishing

## Summary
Safe QA skills submitted by the member and admin accounts could not finish the security check. They ended with “Screening couldn’t complete. Please try publishing again” and were not published. This also happened after repairing a rejected script and when the admin enabled Auto-assign.

## Environment
- Web, dev/test https://web.theplaud.com (backend api.staging.theplaud.com), US.
- Browser: Chrome 159.0.8154.113.
- Workspace: QA-AudioDeletion-F-Explore (ws_jsgCIGHHoY).
- Member: qa-test-us-eh3aq6c9, user ID 638023b8afe34abea464e118e36a790f.
- Owner acting as admin: qa-test-us-cwj0ty2o, user ID 6024491e8bb34801aa27c7dcb6a15ef3.

## Steps
1. In Workspace F, import a uniquely named QA skill with safe instructions. We tested a skill that returns a fixed QA version tag, a repaired script, and an admin skill with a safe echo script.
2. Open the skill from Tools → Skills → Manage → Custom skills.
3. Select Publish or Update, then Submit for review. For the admin check, turn on Auto-assign first.
4. Wait for the check and open View reason when the error appears.

## Expected
The security check finishes and the safe skill is published. A repaired skill can be republished. An approved admin skill with Auto-assign is added to Workspace defaults.

## Actual
The check could not finish, and none of these submissions became published skills. The member’s notification email says the problem is on Plaud’s side. Backend logs are needed to find the cause.

Confirmed in TS-004, TS-009 and TS-027. In TS-009, the saved script was checked again after reloading: it contained `echo done` and no `rm -rf` command. The admin and member submissions were checked in both the contribution list and the reason dialog.

- Member first-publish failure: December 29, 2026, 12:03:52 PM PST.
- Admin Auto-assign failure: December 29, 2026, 1:43:34 PM PST.
- Repaired-skill failure: December 29, 2026, 1:43:56 PM PST.

![Admin Auto-assign could not finish screening](https://michael-deen.github.io/plaud-audit-log-report/team-skills-dev-20261229/TS-027-screening.png)

![Repaired skill could not finish screening](https://michael-deen.github.io/plaud-audit-log-report/team-skills-dev-20261229/TS-009-screening.png)

[Regression report](https://michael-deen.github.io/plaud-audit-log-report/team-skills-dev-20261229/)

[Linear issue TEA-4496](https://linear.app/plaud/issue/TEA-4496) · Parent: TEA-4459 · Status: Planning

The supplied S-ok and S-wd samples also could not finish the security check. The fixed S-fix-prime ZIP showed the same error on December 29, 2026, at 2:29:32 PM PST; the Version 2 recap sample did too at 2:29:43 PM PST. Both were submitted as new QA skills in Workspace F.

[Video: reopen the failed fixed sample and view its reason](https://michael-deen.github.io/plaud-audit-log-report/team-skills-dev-20261229/fixed-sample-security-check.mp4)
