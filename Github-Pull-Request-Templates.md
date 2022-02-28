Pull request templates need to be:
1. fast to fill out
   - I use snake_case because I can double click to replace the prompt
   - If almost all PRs have common copy, just put it in the PR template
2. have just enough process to get the job done
   - If your repo is a monorepo, you probably need more instructions
   - If your repo has a lot of visuals, ask for screenshots

Keep checklists out of the template. There are some loopholes as triggers for automation, but checklists become noise that humans ignore and unchecked items make it look like your PR is a work in progress.

## Minimal PR template

I don't even make this a `PULL_REQUEST_TEMPLATE.md`.

```
description_of_the_value_of_this_PR_and_implementation_notes
```

## My go to PR template

This becomes a `PULL_REQUEST_TEMPLATE.md` so I can avoid typing the headers.

```
description_of_the_value_of_this_PR_and_implementation_notes

## Risks

paragraph_describing_what_the_negative_impact_could_be

## Verifying the change

testing_instructions__include_screenshots_for_visual_changes
```

The summary/benefit section should have all the context needed to solve the problem should be here. Readers shouldn't have to reference a JIRA/Trello/Github Issue. If one exists, copy paste the content in.

**Risks** documents the potential negative impact of this PR. By making people associate risk with how easy a PR is to review, we encourage less risky PRs. Breaking changes should go into the summary.

**Verifying the change** should have everything the reviewer needs to do to test your change:
* `curl` commands
* log output
* screenshots


https://docs.google.com/presentation/d/1B9-IjIEJN50KiRVkLqTuE2ZFb--Z0jKSPMKs9VzOsU0/edit#slide=id.p