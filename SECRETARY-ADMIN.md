# OpenID Foundation publication actions - Secretary team

## How to process a PR containing a proposed publication

As described in [README.md](https://github.com/openid/publication/blob/main/README.md), once an authorised WG co-chair or document editor has created a branch and submitted a PR, the automated checks will run and post a comment on the PR with the results.

### Review process

1. Check the automated check results in the PR comments - look for any failures
2. Check the GitHub Pages preview links to verify the specs look correct
3. Verify that the documents submitted originate from the WG whose sub-directory is being used
4. If satisfied, approve the PR via the "Files Changed" tab review
5. On approval, the **Publish Prep** workflow will check approval permissions and post a comment previewing the files and URLs to be published
6. **Merge the PR** to publish

On merge, the publish workflow will automatically generate the correctly-named files in `sync/specs/`, deploy them to the web server, purge CDN caches, and comment on the PR with the published URLs. If publication fails, an issue is automatically opened.

### Approval permissions

- **Secretary team** can approve any publication type (drafts, finals, errata, implementers drafts)
- **WG co-chairs/editors** (listed in CODEOWNERS) can approve working group drafts, but only if the publication checks pass
- **Final, Errata, and Implementers Draft** publications always require secretary team approval

This requires "Require review from Code Owners" enabled in branch protection for main.

### Implementers Drafts

When a draft is proposed as an Implementers Draft, it is initially published as a regular draft with a draft number suffix. Once there has been a positive vote for "Implementers Draft" status, the draft files need to be copied to files with an `-ID#` suffix. This currently needs to be done via a manual change by the Secretary or their delegate.

## How to manage WG co-chair/editor access

WG co-chair and editor access is managed through GitHub "openid" organisation level teams and the `/.github/CODEOWNERS` file in this repository.

The "openid" organisation has teams set up in a hierarchy as follows:
- The root openid teams list includes "working-groups" team - see https://github.com/orgs/openid/teams
- The "working-groups" team in turn has teams within it - see https://github.com/orgs/openid/teams/working-groups/teams
- As an example the "wg-abconnect" team has a team within it called "wg-abconnect-editors" - see https://github.com/orgs/openid/teams/wg-abconnect/teams
- The "wg-abconnect-editors" team is then used in the CODEOWNERS file to grant access to edit files with specific patterns in the /connect sub-directory of the repository:
```
/connect/*.html   @openid/wg-abconnect-editors @openid/secretaryandteam
/connect/*.xml   @openid/wg-abconnect-editors @openid/secretaryandteam
/connect/*.txt   @openid/wg-abconnect-editors @openid/secretaryandteam
/connect/*.md   @openid/wg-abconnect-editors @openid/secretaryandteam
/connect/*.zip   @openid/wg-abconnect-editors @openid/secretaryandteam
```

## How to add a new WG

When a new WG is formed there are some administrative actions required by the administrators of this repository and the "openid" GitHub organisation. The examples use `{wg}` for the WG sub-directory name (e.g. `dchp`).

### GitHub teams

1. Create a `wg-{wg}` team under the "working-groups" team - see https://github.com/orgs/openid/teams/working-groups/teams
2. Create `wg-{wg}-chairs` and `wg-{wg}-editors` teams under `wg-{wg}`, and add the co-chairs and editors. Adding someone who is not a member of the "openid" organisation sends them an invitation, which they must accept before they can approve or push.
3. Give both teams **Write** access to this repository (Settings > Collaborators and teams). CODEOWNERS ignores teams that do not have write access.

### This repository

Make these changes in one PR from a branch that is not a `propose/` branch:

4. Add the `{wg}/` sub-directory with a `README.md` (copy another WG's README and change the name)
5. Add the `{wg}/*.html`, `*.xml`, `*.txt`, `*.md` and `*.zip` rules to `.github/CODEOWNERS`, naming `@openid/wg-{wg}-editors`, `@openid/wg-{wg}-chairs` and `@openid/secretaryandteam`. A PR author cannot approve their own PR, so list the chairs as well as the editors: otherwise an editor's draft can only be approved by the secretary team.
6. Add `'{wg}/**'` to the `on.push.paths` list in `.github/workflows/oidf-publish.yml`. Without it, merging a proposal for the new WG does not run the publish workflow and nothing is published.
7. Add the sub-directory to the WG list in `CLAUDE.md`

Main requires the `OIDF-Publish-Prep` status check, which only runs when a PR is approved, so an admin may need to merge this PR by bypassing branch protection. On merge, the publish workflow runs, finds no HTML files, and exits without publishing anything.

The sub-directory must be on `main` before the WG's first `propose/{wg}/` PR. The publication checks read the list of valid WG sub-directories from `origin/main`, so a proposal for a sub-directory that is only on the PR branch fails.

### openid/publication-checks

8. Add the WG's workgroup name, as it appears in the spec's `workgroup` metadata, to `WG_WORKGROUP_NAMES` in `process.py`. Without it, every proposal for the WG gets a "No known workgroup names" warning.

## How to do manual changes to specs, schemas, or bibxml

The privileged users of this repository can also make changes to any file in the repository and update the webserver.

This is done by updating files under the `sync` directory in the main branch (either directly or via a branch and PR). Changes will be automatically deployed to the web server.
