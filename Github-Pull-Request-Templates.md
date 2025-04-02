Pull request templates need to be:
1. fast to fill out, I use snake_case because I can double click to replace the prompt
2. terse

Don't use checklists; checklists become noise that humans ignore, and unchecked items make it look like your PR is a work in progress.
Reserve checklists for TODO lists and maybe as triggers for automation

## My go to PR template

`.github/PULL_REQUEST_TEMPLATE.md`

```
description_of_the_value_of_this_PR_and_implementation_notes

## Risks

paragraph_describing_what_the_negative_impact_could_be

## Verifying the change

testing_instructions__include_screenshots_for_visual_changes
```

The summary section should have all the context needed to solve the problem should be here. Readers **should never** have to navigate a JIRA/Trello/Github to learn more. If one exists, copy paste the content in. If your PR needs special steps to deploy, write them down.

**Risks** documents the potential negative impact of this PR. By making people associate risk with how easy a PR is to review, we encourage less risky PRs. This should be short. If you're not sure if it goes in Risks or Summary, put it in Summary. For example breaking changes should go into the summary.

**Verifying the change** should have everything the reviewer needs to do to test your change:
* `curl` commands
* API responses
* log output
* screenshots

Things to communicate in a pull request description:
1. cost/benefit of a feature
   1. document technical debt cost like how bills research cost in a fiscal note

https://docs.google.com/presentation/d/1B9-IjIEJN50KiRVkLqTuE2ZFb--Z0jKSPMKs9VzOsU0/edit#slide=id.p