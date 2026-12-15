# Jira to GitHub issues: production plan

2026-12-10 · Dan Field

All Fedora issue tracking moves to GitHub issues in fcrepo/fcrepo. Open Jira issues and open GitHub issues in the other fcrepo and fcrepo-exts repositories created on or after a cutoff date are migrated there; everything in Jira is kept as a read-only archive under fedora.info.

## Current state

A dry run on 2026-09-29 exported all of Jira, built the archive and imported 129 issues into a test repository without errors. Nothing has changed in fcrepo/fcrepo issues or in Jira.

| Item | State on 2026-12-10 |
| --- | --- |
| Jira project FCREPO | 4006 issues, 190 open; 8 created since the dry-run export |
| GitHub open issues, fcrepo and fcrepo-exts | 80, of which 74 are outside fcrepo/fcrepo |
| Repositories holding most of those 74 | Fedora-API-Test-Suite 25, fedora-migration-paths 22, fcrepo-specification 7 |
| Open pull requests, both organisations | 23, not affected by this plan |
| Issue forms, SECURITY.md, PR template | [fcrepo/fcrepo#2349](https://github.com/fcrepo/fcrepo/pull/2349), open, awaiting review |
| Archive repository fcrepo/jira | Not created |
| Dry-run archive | [fedora.info/jira-test](https://fedora.info/jira-test/), 3998 issue pages |
| Dry-run import | [fcrepo/jira-test issues](https://github.com/fcrepo/jira-test/issues), 129 issues and 124 comments |

The export read Jira anonymously. About 113 issue keys are not visible that way; the production export uses an admin token to include them.

## Cutoff date

Recommended cutoff: 2021-07-01, the Fedora 6.0.0 release. Open issues created on or after the cutoff are migrated. Open issues created before it are not migrated: Jira ones stay in the archive, GitHub ones are closed in place and stay readable.

| Cutoff | Open Jira issues migrated | Open GitHub issues in scope |
| --- | --- | --- |
| 2020-01-01 | 123 | 43 |
| 2021-07-01 (6.0.0 release) | 66 | 18 |
| 2023-01-01 | 44 | 14 |
| 2024-01-01 | 35 | 13 |

The GitHub column counts both organisations and includes the 6 issues already in fcrepo/fcrepo. An older issue that is still wanted can be added to the migration by key.

## Decisions needed

- [ ] Cutoff date.
- [ ] Cutover date. Jira is read-only from that day.
- [ ] Whether fcrepo-specification and Fedora-API-Test-Suite keep their own issues or move to fcrepo/fcrepo with the rest.
- [ ] Whether to archive repositories with no commits since 2020 (fcrepo-vagrant, fcrepo-webapp-plus, fedora-migration-paths) instead of redirecting their issues.
- [ ] Mapping for Jira components `F6 OAI-PMH Service` and `f4-utility`, and whether `f4-camel` maps to fcrepo-camel or fcrepo-camel-toolbox.
- [ ] Which Jira users are mapped to GitHub accounts. The dry run mapped six: Dan Field, Danny Bernstein, Jared Whiklo, Ben Pennell, Peter Winckles, Michael Ritter.
- [ ] How long Jira stays read-only before the subscription is cancelled.

## Phases

Phases 1 to 3 happen before the cutover day and change nothing users see. Phases 4 to 8 run on the cutover day, in order.

1. **Decide.** Committers settle the items under Decisions needed.
2. **Prepare.**
   - Merge fcrepo/fcrepo#2349.
   - Create fcrepo/jira with GitHub Pages enabled, so the archive is served at fedora.info/jira.
   - Create the `repo:` labels and the milestones in fcrepo/fcrepo.
3. **Triage.** Give each in-scope Jira issue without a component a `repo:` label. About half had no component in the dry run.
4. **Freeze.** Set Jira read-only with a banner pointing to fcrepo/fcrepo. Announce on Slack and the mailing list.
5. **Migrate Jira.**
   - Export all issues and attachments with an admin token.
   - Publish the archive to fcrepo/jira.
   - Import the in-scope issues into fcrepo/fcrepo.
   - Rebuild the archive so each migrated issue links to its GitHub issue.
6. **Consolidate GitHub issues from other repositories.**
   - In scope, fcrepo organisation: transfer to fcrepo/fcrepo. Comments are kept and the old URL redirects.
   - In scope, fcrepo-exts: recreate in fcrepo/fcrepo with a link back and close the original. GitHub cannot transfer issues between organisations.
   - Created before the cutoff: close as not planned with a standard comment.
7. **Redirect.**
   - Add a `.github` repository to each organisation whose issue chooser links to fcrepo/fcrepo.
   - Update the pull request template in each active repository.
   - Add an autolink on each active repository so `FCREPO-1234` links to the archive.
8. **Verify.** Compare issue and comment counts with the export, check 10 issues by hand, and check archive links and attachments.
9. **Decommission.** Comment on each migrated Jira issue with its GitHub URL. Keep Jira read-only for the agreed period, then cancel it. Delete fcrepo/jira-test.

The dry run took 7 minutes to export, 1 minute to build the archive and 10 minutes to import 129 issues. The export, archive, convert and import scripts are in the `tools` directory of fcrepo/jira-test.

## Risks

- **Notifications.** Assigning users and transferring issues both notify people. Both are done only on the cutover day. Jira text is escaped on import, so it creates no mentions or issue references.
- **Archive is the only copy after shutdown.** Verify the archive, including restricted issues and attachments, before the Jira subscription is cancelled.
- **Broken links during the cutover.** Migrated issues link to fedora.info/jira for attachments and older issues. The archive is published before the import so those links work from the start.
- **Markup conversion.** Tables, code blocks and images converted correctly in the dry run. Review the converted text of the in-scope issues again before the import.
- **Issues opened in other repositories after the cutover.** The `.github` issue chooser sends reporters to fcrepo/fcrepo, but people with write access can still open blank issues elsewhere.

## Links

- [fcrepo/fcrepo#2349](https://github.com/fcrepo/fcrepo/pull/2349): issue forms, SECURITY.md, pull request template, Jira links replaced
- [Dry-run archive](https://fedora.info/jira-test/); example issue page: [FCREPO-4109](https://fedora.info/jira-test/FCREPO-4109)
- [Dry-run imported issues](https://github.com/fcrepo/jira-test/issues)
- [Migration scripts and mappings](https://github.com/fcrepo/jira-test/tree/main/tools); the commands for phases 4 to 9 are in [cutover.md](https://github.com/fcrepo/jira-test/blob/main/tools/cutover.md)
- [Jira project FCREPO](https://fedora-repository.atlassian.net/browse/FCREPO)
