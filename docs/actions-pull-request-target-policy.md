# Actions policy: pull_request_target for the draft labeler

## 1. Purpose

The Draft PR Labeler adds the `🚧 Draft` label to draft pull requests and removes it when the pull request is marked ready for review. GitHub's own draft marker is hard to see in the pull request list, so the label makes drafts stand out.

The logic lives in this repository, in `.github/workflows/draft-label.yml`, as a reusable workflow. Each repository that uses it has a small caller workflow with the same path, `.github/workflows/draft-label.yml`, that runs on `pull_request_target`. Today these repositories use it:

1. `nunit/nunit`
2. `nunit/nunit3-vs-adapter`

## 2. Why pull_request_target

Most outside contributions come from forks. On the `pull_request` event, a pull request from a fork gets a read-only token, so the workflow cannot add or remove a label. On `pull_request_target`, the workflow runs in the context of the base repository and gets a token that can write labels.

## 3. Why the policy is needed

GitHub now blocks `pull_request_target` in public repositories by default. A blocked workflow fails at startup with:

> GitHub restricts `pull_request_target` on public repositories by default. To allow the event trigger, configure an Actions policy.

The labeler has failed this way on every pull request since 2026-12-03. See [Securely using pull_request_target](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target).

## 4. Why this use is safe

`pull_request_target` is dangerous when a workflow checks out and runs code from the pull request while it holds a write token or secrets. The draft labeler does not do that:

1. It does not check out any code.
2. It reads only pull request metadata (the draft flag and the labels) through the GitHub API.
3. Its only write is adding or removing the `🚧 Draft` label.
4. It uses no secrets, only the default `GITHUB_TOKEN` with `pull-requests: write`.

Any change to the reusable workflow must keep these four properties. A change that checks out pull request code must move to `pull_request` instead.

## 5. Policy

Allow `pull_request_target` only for the draft labeler workflow path. All other workflows keep GitHub's default block.

| Field         | Value                                                |
|---------------|------------------------------------------------------|
| Level         | Organization `nunit`                                 |
| Name          | Allow pull_request_target for draft-label            |
| Enforcement   | Active                                               |
| Rule          | Restrict events, allowed event `pull_request_target` |
| Workflow path | `.github/workflows/draft-label.yml`                  |

Do not apply the rule to all workflows (`~ALL`). The event rule is an allowlist: events that are not listed are blocked for the workflows it targets. On all workflows it would block `push` and `pull_request`, which CI needs.

## 6. How to set it up

An organization owner does this in the browser:

1. Open the `nunit` organization, then Settings, then Actions, then Policies.
2. Create a new policy with the values in section 5.
3. Save it.
4. Convert any open pull request to a draft and back, and check that the Draft PR Labeler run succeeds and the label appears and disappears.

The same policy can be set through the REST API (`POST /orgs/nunit/actions/policies`), which needs a token with the `admin:org` scope. Read the existing policies with `GET /orgs/nunit/actions/policies` first, and compare the payload with what the API returns, because the payload format has not been tested here.

## 7. Adding a repository

To use the labeler in another public `nunit` repository:

1. Add the caller workflow at exactly `.github/workflows/draft-label.yml`, so the policy path matches. Copy it from `nunit/nunit`.
2. Pin the reusable workflow to a commit SHA, as the existing callers do.
3. Add the repository to the list in section 1.

## 8. Pull requests opened while the workflow was blocked

Pull requests opened between 2026-12-03 and the day the policy is in place did not get the label. The workflow runs on `opened`, `converted_to_draft` and `ready_for_review`, so those pull requests get the label the next time one of these events happens. To fix a draft at once, convert it to ready for review and back to draft.
