```
Your PR title should follow https://www.conventionalcommits.org. Some common
prefixes are `fix:` `feat:`, `chore:`, and `docs:`. Delete this line after your
PR title is set.

paragraph_describing_why_you_are_doing_this_change

## Risks

paragraph_describing_what_the_negative_impact_could_be

## Verifying the change

In the Virtual environment (`workon cnee-django`):

* `make test`
```

1st paragraph is an introduction to semantic commits
2nd graf is
* All context needed to solve the problem should be here
  * Users shouldn't have to reference a JIRA/Trello/Github Issue. If one exists, copy paste the content in.

Risk document how risky this PR is.
* By making people associate risk with how easy a PR is to review, we encourage less risky PRs

Verifying
* Everything a user needs to do to test your change should be here
* Include log output, screenshots