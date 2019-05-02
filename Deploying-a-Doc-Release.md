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
   [okta-developer-docs rn-entry-20xx.xx.x]$ git push -u origin rn-entry-20xx.xx.x
   ```

1. Make a screenshot of the entry and send it for Security approval.

1. After Security approves, create a doc PR against the Release Branch in GitHub:
    - Click **New Pull Request**
    - Select base: release-20xx.xx.x and then compare: release-20xx.xx.x
    - Click **Create PR**
    - Assign a developer docs writer as a reviewer
    - Confirm that you only see the expected changes and that all the tests pass

1. After the PR is approved and all tests pass, **Squash and merge** the PR into the release branch

### Merge All Relevant Pre-Existing PRs

You should now have the Release Notes entry merged into the release branch. The next step should be to merge all other relevant PRs into the release branch. 

If applicable, you should now add any links from the Release Notes out to the updated documentation. To do this, you should pull down the updated release branch and build a preview of the site:

   ```
   [okta-developer-docs rn-entry-20xx.xx.x]$ git checkout release-20xx.xx.x
   [okta-developer-docs release-20xx.xx.x]$ git pull
   [okta-developer-docs release-20xx.xx.x]$ yarn dev
   ```

Once the site is built, you should be able to navigate to any sections of new documentation and copy the required URLs and anchors for your links. Once you are down, add and commit your changes.

   ```
   [okta-developer-docs release-20xx.xx.x]$ git commit -am "Adding links"
   ```

### (Monthly only) Update the Event Types Catalogue

If (and only if) this is a Monthly release, you should update the Event Types Catalogue JSON. 

> Before you can run this script, make sure you are connected to the VPN.

   ```
   [okta-developer-docs release-20xx.xx.x]$ npm run update-event-types
   ```

If there are any updates (which you can confirm with a `git status`), make sure to add and commit them.

   ```
   [okta-developer-docs release-20xx.xx.x]$ git commit -am "Updated event types catalogue"
   [okta-developer-docs release-20xx.xx.x]$ git push
   ```

At this point, you can create a PR for the release branch into the `master` branch, ask a fellow dev doc writer for approval, and wait for the Monolith deploy email.

### Deploy the Doc Release

Once you get the Monolith deployment notification, you can **Squash and merge** the PR into the Master branch. The documentation update(s) should be live within 20-30 minutes.