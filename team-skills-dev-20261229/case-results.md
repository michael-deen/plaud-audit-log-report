| Case | Result | Notes |
|---|---|---|
| TS-001 | PASS |  |
| TS-002 | PASS |  |
| TS-004 | FAIL | A valid skill submission failed to complete screening after multiple publication attempts. The UI asks the user to try again, and the notification email says the problem is on Plaud’s side. However, the reason dialog incorrectly labels it as a community-guidelines rejection. The underlying cause has not been confirmed. Issues: https://linear.app/plaud/issue/TEA-4496 (security check failure); https://linear.app/plaud/issue/TEA-4497 (incorrect rejection message). |
| TS-005 | PASS |  |
| TS-006 | NOT RUN | This case compares banners on a rejected skill and a published skill. Rejected skills were available, but no Team skill passed the security check, so we could not prepare the published skill needed to start the case. |
| TS-008 | PASS |  |
| TS-009 | FAIL | We removed the unsafe command from the script and saved the change. Plaud couldn’t finish the security check when we submitted it again, so the fixed skill wasn’t published. Issues: https://linear.app/plaud/issue/TEA-4496 (security check failure); https://linear.app/plaud/issue/TEA-4497 (incorrect rejection message). |
| TS-013 | NOT RUN | This case needs a published Version 1 skill that another member has installed. No Team skill passed the security check, so we could not prepare that starting setup. |
| TS-014 | NOT RUN | This case checks that Version 1 stays available while Version 2 is in review. No Team skill was approved at Version 1, so there was no published version to update or compare. |
| TS-015 | NOT RUN | This case needs two members with Version 1 installed and an approved Version 2 update. No Team skill passed the first security check, so we could not prepare either version. |
| TS-016 | NOT RUN | This case checks a rejected update while an older published version remains usable. We could create a rejected skill, but no Version 1 was approved, so the required older published version was unavailable. |
| TS-018 | NOT RUN | This case starts with a published Version 1 skill and edits it again while Version 2 is in review. No Version 1 was approved, so we could not prepare that starting setup. |
| TS-019 | NOT RUN | This case needs a published Version 1 skill followed by two rejected updates. We could test first-time rejection, but no Version 1 was approved, so the update sequence could not be prepared. |
| TS-020 | NOT RUN | This case checks whether an author can install their own published Team skill. No Team skill passed the security check, so there was no published skill to use for this check. |
| TS-022 | NOT RUN | This case needs a published skill installed by another member before it is unpublished. No Team skill was approved, so we could not prepare the published skill or the member’s installed copy. |
| TS-023 | NOT RUN | This case starts with a skill that was published, installed by another member, and then unpublished. No Team skill passed the first security check, so we could not prepare that history. |
| TS-024 | NOT RUN | This case needs a published Team skill that another member has installed. I checked the owner, second admin, and member accounts in Workspace F: none has a published skill available, and Added skills only contains Plaud’s built-in skills. Those built-ins do not meet this case’s starting setup. The publication attempts also did not complete the security check, so we could not create the required skill. |
| TS-027 | FAIL | The admin turned on Auto-assign and tried to publish the skill. Plaud couldn’t finish the security check, so the skill wasn’t published or automatically added for team members. Issues: https://linear.app/plaud/issue/TEA-4496 (security check failure); https://linear.app/plaud/issue/TEA-4497 (incorrect rejection message). |
| TS-028 | NOT RUN | This case needs an approved skill with Auto-assign on and a member who has not joined F. The Auto-assign submissions did not pass the security check, and all three supplied accounts already belong to F. Both parts of the starting setup were unavailable. |
| TS-029 | NOT RUN | This case removes and reinstalls a Workspace default. The Auto-assign submissions did not pass the security check, so no Workspace default was available for the member to remove. |
| TS-030 | NOT RUN | This case checks that a Workspace default updates for members with Auto-update on and off. No Workspace default was approved at Version 1, so we could not prepare the installed copies or submit its Version 2 update. |
| TS-031 | NOT RUN | This case turns off Auto-assign after one member has kept the default and another has removed it. No Workspace default was approved, so neither member’s starting setup could be prepared. |
| TS-035 | NOT RUN | This case needs an installed Team skill and an installed public skill, with both authors able to publish newer versions. No Team skill was approved, and we did not have a public-skill author account that could release an update. Both update paths are required for this case. |
| TS-036 | PASS |  |
| TS-040 | Deferred |  |
| TS-041 | NOT RUN | This case checks the chat picker with an Added skill, a Workspace default, and a custom skill. Added and custom skills were available, but no Workspace default passed approval, so we could not prepare the full starting setup. |
| TS-044 | PASS |  |