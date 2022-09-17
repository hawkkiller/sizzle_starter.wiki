## Designing issues

- Title should start with the tag **[FR]** or **[BUG]** explaining the mission of this issue
- After the tag, words must be quoted with "`"
- Description should show the idea. Why do you propose this issue, what should it solve or how is it useful(write use cases)?

## Designing PRs

- Title should start with a tag that contains the issue number(e.g. [#x(x=issue number)])
- After the tag, words must be quoted with "`"
- In the description, there could be some explanation of what this PR exactly changes. 
- If this PR closes some issue, there must be "Closes #x(x=**issue number**)

## Designing commits

- Title should start with a tag that contains the issue number(e.g. [#x(**x=issue number**)])
- After the tag, there is a short explanation of what this commit changes. 

## Milestones

- Milestone in another word is "Release"
- When all issues in milestones are closed, we create a release in GitHub(new tag with some sort of changelog and explanations)

## Branches

- If you create a branch then this branch is associated with some issue.
- If it is not associated, then create an issue and then the desired branch.
- Naming - (feature\bugfix\hotfix)/gh-(#x(x=**issue number**)-very-short-description
- After a PR the branch is removed.

## If you face a bug or have a new idea, etc.

1. Create a [BUG] or [FR] issue with an explanation
2. Create a branch according to the branch creating rules.
3. Work