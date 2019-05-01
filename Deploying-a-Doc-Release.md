> **Work In Progress** <img src="https://thumbs.gfycat.com/JoyfulAfraidAltiplanochinchillamouse.webp" align="right" width="256px">

This page is intended for Developer Documentation writers looking to deploy documentation updates related to a numbered release. Put differently, it shows you how to get `release-20xx.xx.x` into `master` cleanly, with all required documentation updates for that release.

### Prerequisites

Before you start, you should have already gotten approved Release Note text via the internal process.

### Create an API Release Notes Entry

1. Check out the relevant release branch: 
   
   ```
   [okta-developer-docs branch]$ git checkout release-20xx.xx.x
   ```

1. Create a branch for your release notes entry:
   
   ```
   [okta-developer-docs release-20xx.xx.x]$ git checkout -b rn-entry-20xx.xx.x
   ```

1. Create a new directory and file under `/docs/change-log`, following the naming pattern. Copy the contents of a previous entry and update the text accordingly.

1. You should confirm that every entry in the Release Notes either (1) has a corresponding [open doc PR](https://github.com/okta/okta-developer-docs/pulls), or (2) does not require a documentation update (bugs, for example).

1. Once you are happy with the entry, save it, add the new file, create a git commit, and push your branch up.

    ```
   [okta-developer-docs rn-entry-20xx.xx.x]$ git add .
   [okta-developer-docs rn-entry-20xx.xx.x]$ git commit -m "Adding new rn entry"
   [okta-developer-docs rn-entry-20xx.xx.x]$ git push -u origin release-20xx.xx.x
   ```

1. Make a screenshot of the entry and send it for Security approval.

1. After Security approves, create a doc PR against the Release Branch in GitHub:
    - Click **New Pull Request**
    - Select base: release-20xx.xx.x and then compare: release-20xx.xx.x
    - Click **Create PR**
    - Assign a developer docs writer as a reviewer
    - Confirm that you only see the expected changes and that all the tests pass
    - After the PR is approved and all tests pass, merge the PR into the release branch

### Merge All Relevant Pre-Existing PRs

### Update the Event Types Catalogue

### Confirm Your Updates

