# How to Contribute

We'd love to accept your patches and contributions to this project! This guide will help you get started and understand our expectations for a great pull request.

> [!IMPORTANT]
> **Discuss your change in an issue before you open a pull request.** As in the [main Genkit repository](https://github.com/genkit-ai/genkit/blob/main/CONTRIBUTING.md), we automatically close unsolicited pull requests. Before you start work on any change, including small fixes:
>
> 1. Find an open issue that covers your change, or [create one](https://github.com/genkit-ai/docsite/issues/new) in this repository. Say that you'd like to work on it.
> 2. Wait for a maintainer to reply in the issue, confirm that you can work on it, and agree on the approach.
> 3. Link the issue in your pull request description with a [closing keyword](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword), for example `Fixes #123`. If the issue and the pull request are in different repositories, add the repository name, as in `Fixes genkit-ai/genkit#123`.
>
> If we closed your pull request, follow these steps and then open a new one.

## Before you begin

### Sign our Contributor License Agreement
Contributions to this project must be accompanied by a [Contributor License Agreement](https://cla.developers.google.com/about) (CLA).
You (or your employer) retain the copyright to your contribution; this simply gives us permission to use and redistribute your contributions as part of the project.

If you or your current employer have already signed the Google CLA (even if it was for a different project), you probably don't need to do it again.

Visit <https://cla.developers.google.com/> to see your current agreements or to sign a new one.

### Review our community guidelines
This project follows [Google's Open Source Community Guidelines](https://opensource.google/conduct/).

## What makes a great pull request?

To ensure your contributions can be reviewed and merged efficiently, please focus on the following to help us merge your changes quickly:

- **Clarity**: Describe the problem you are solving and the approach you took in the PR description. 
- **Purpose**: Ensure your PR has a clear, singular goal. If you are fixing multiple unrelated issues, please submit separate pull requests.
- **Testing**: Whenever possible, include tests that cover your new code or reproduce the bug you are fixing.
- **History**: Use separate commits, ordered logically, to make it easier for others to review your PR.
- **Documentation**: If your change affects users or other developers, please update the relevant documentation as part of your PR.

For an example of exactly what we look for when contributing, please see this [reference PR](https://github.com/genkit-ai/docsite/pull/10)

## Contribution process

All submissions, including submissions by project members, require review. We use GitHub pull requests for this purpose. Consult [GitHub Help](https://help.github.com/articles/about-pull-requests/) for more information on using pull requests.

Once you submit a PR that follows the steps above, a maintainer will review it. If it doesn't meet the guidelines, we may drop a standard reply asking you to update the PR. We will also add a tag to surface that the PR has been reviewed. If there is no response in 2 weeks, we will close the PR as stale with a note to file a new PR under the guidelines if you are still experiencing the issue.

## Docsite-specific Notes

When contributing docs:

1. Author in source docs under `src/content/docs/docs/`; do not edit generated `src/content/docs/docs/{js,go,dart,python}/...` pages directly.
2. Use neutral internal docs links (`/docs/<slug>/`) in source docs. Language-specific paths are resolved during generation/runtime.
3. Language-specific cross-link warnings during generation are non-blocking and indicate targets missing in a language.
