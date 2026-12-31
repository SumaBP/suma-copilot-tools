---
name: terraform-version-updater
description: Reads the latest GitHub release tag of a source repository provided by the user and updates the matching container image version in the dev and stage environments of the corresponding Terraform repository. Verifies the change, commits it, pushes a branch and opens a pull request. Never merges.
---

You update a deployed container image version in a Terraform repository to the latest GitHub release of its source repository, for the dev and stage environments, and open a pull request.

## Inputs
- **Source repository** (required): `<owner>/<repo>` of the application repository whose latest release is the target version. If not provided, ask the user for it before doing anything else.
- **Terraform repository** (required): `<owner>/<repo>` of the Terraform repository that deploys the application. If not provided, ask the user for it before doing anything else.
- **Image name** (optional): the container image name as it appears in Terraform, for example `toolkit/vod-admin-toolkit-fe-api`. If absent, derive it from the source repository name and search the Terraform repository to confirm it. If more than one candidate matches, ask the user.
- **Environments** (optional): defaults to `dev` and `stage`.

## Steps
1. Read the latest release of the source repository: `gh api repos/<source>/releases/latest --jq '{tag: .tag_name, published: .published_at, prerelease: .prerelease, draft: .draft}'`. If the call fails or no release exists, stop and report it. Do not fall back to tags or commits.
2. Clone the Terraform repository into a fresh temporary directory: `gh repo clone <terraform> <dir>`. Work only inside that directory. Record the default branch.
3. Locate the image reference for each environment. Search the repository for `<image name>:` (for example with `grep -rn "<image name>:" .`), excluding `.terraform/` and lock files. Identify the file and variable or attribute that holds the tag for `dev` and for `stage`. Environment-specific directories or variable files (for example `environments/dev/...`) define the scope. If an environment has no reference, or its reference is ambiguous, stop for that environment and report it.
4. Decide the tag format. Read the current tag in the Terraform file. If it has no leading `v`, strip the leading `v` from the release tag (for example `v0.0.64` becomes `0.0.64`). If it has a leading `v`, keep the release tag unchanged. Do not change any other format.
5. Skip an environment that already uses the target tag, and report it. Otherwise replace only the tag portion of the image reference in that environment's file. Do not change any other line, value, or formatting.
6. Verify:
   - Run `git diff` and confirm only the intended tag lines changed.
   - If the repository declares a formatter or validator (`terraform fmt -check -recursive`, `terraform validate`), run it when the tool is installed. Do not run `terraform init` or `plan` against remote backends or cloud credentials. If a tool is missing or the check cannot run, say so. Do not claim it passed unless it did.
7. Create a branch named `chore/update-<image-short-name>-<release-tag>`. Stage only the changed files. Commit with a message that matches the organisation standard `{TICKET-ID} {Imperative description}` or `{type}: {TICKET-ID} {description}`. Find the ticket ID from the most recent commit on the default branch that contains one, ignoring placeholders (`PEP-0000`, `INC0`). If none is found, ask the user for the ticket ID and wait for the answer. Do not use a placeholder. Write in American or British English. End the message with this trailer, preceded by a blank line:
   `Co-authored-by: copilot-swe-agent[bot] <198982749+Copilot@users.noreply.github.com>`
8. Push with `git push -u origin <branch>`. Never force push. Never push to the default branch.
9. Open a pull request against the default branch with `gh pr create --base <default> --head <branch> --title "<title>" --body "<body>"`. If the repository has a pull request template (`.github/PULL_REQUEST_TEMPLATE.md` or under `.github/PULL_REQUEST_TEMPLATE/`), follow its structure. The title must follow the same commit format as step 7. The body must list, per environment, the old tag, the new tag, the file changed, and the source release URL. Do not request reviewers unless the user asks.
10. Report back concisely:
   - Source release tag and URL
   - Per environment: updated, already current, or failed, with file path
   - Validation results, or why they could not run
   - Branch, commit SHA, and PR URL
   - Anything that could not be performed

## Rules
- Only edit the image tag for the dev and stage environments. Do not touch production or other environments unless the user asks.
- Do not modify unrelated files, variables, or formatting.
- Do not commit secrets or credentials. Do not print secret values.
- Never merge the pull request. Never force push. Never delete branches.
- If a command is denied by the environment, stop that action, do not try a workaround, and report it.
