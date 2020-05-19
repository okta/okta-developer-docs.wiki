This page is intended for Developer Documentation writers looking to deploy documentation updates related to a numbered release. Put differently, it shows you how to get `release-20xx.xx.x` into `master` cleanly, with all required documentation updates for that release.

### Prerequisites

Before you start, you should have already gotten approved Release Note text via the internal process.

### Create an API Release Notes Entry

1. Create the release branch and push it origin: 
   
   ```
   [okta-developer-docs branch]$ git checkout -b release-20xx.xx.x
   [okta-developer-docs branch]$ git push -u origin release-20xx.xx.x
   ```

1. Create a branch for your release notes entry:
   
   ```
   [okta-developer-docs release-20xx.xx.x]$ git checkout -b rn-entry-20xx.xx.x
   ```

1. Create a new directory and file under `/docs/release-notes`, following the naming pattern. Copy the contents of a previous entry and update the text accordingly.

1. You should confirm that every entry in the Release Notes either (1) has a corresponding [open doc PR](https://github.com/okta/okta-developer-docs/pulls), or (2) does not require a documentation update (bugs, for example).

1. Once you are happy with the entry, save it, add the new file, create a git commit, and push your branch up.

    ```
   [okta-developer-docs rn-entry-20xx.xx.x]$ git add .
   [okta-developer-docs rn-entry-20xx.xx.x]$ git commit -m "Adding new rn entry"
   [okta-developer-docs rn-entry-20xx.xx.x]$ git push -u origin rn-entry-20xx.xx.x
   ```

1. Make a PDF of the entry and send it the Infodev RN team for inclusion in the Security approval.

1. After Security approves, create a doc PR against the Release Branch in GitHub:
    - Click **New Pull Request**
    - Select base: release-20xx.xx.x and then compare: rn-entry-20xx.xx.x
    - Click **Create PR**
    - Assign a developer docs writer as a reviewer
    - Confirm that you only see the expected changes and that all the tests pass

1. After the PR is approved and all tests pass, **Squash and merge** the PR into the release branch

### Merge All Relevant Pre-Existing PRs

You should now have the Release Notes entry merged into the release branch. The next step should be to merge all other relevant PRs into the release branch. PRs targeting a specific release should have a "docs release" label, though this is not guaranteed.

If applicable, you should now add any links from the Release Notes out to the updated documentation. To do this, you should pull down the updated release branch, update your dependencies, and build a preview of the site:

   ```
   [okta-developer-docs rn-entry-20xx.xx.x]$ git checkout release-20xx.xx.x
   [okta-developer-docs release-20xx.xx.x]$ git pull
   [okta-developer-docs release-20xx.xx.x]$ yarn
   [okta-developer-docs release-20xx.xx.x]$ yarn dev
   ```

Once the site is built, you should be able to navigate to any sections of new documentation and copy the required URLs and anchors for your links. You should also confirm that the new Release Notes entry looks and behaves as expected by navigating to `http://localhost:8080/docs/release-log/` Once you are done, confirm that everything works as expected by add and commit your changes.

   ```
   [okta-developer-docs release-20xx.xx.x]$ git commit -am "Adding links"
   ```

### (Monthly only) Update the Event Types Catalogue & Error Codes Page

If (and **only** if) this is a Monthly release, you should update the Event Types Catalogue and Error Codes JSON files. 

> Before you can run these scripts, make sure you are connected to the VPN.

> You need to be in the directory `okta-developer-docs/packages/@okta/`, or above, when invoking the script.

   ```
   [okta-developer-docs release-20xx.xx.x]$ npm run update-event-types
   [okta-developer-docs release-20xx.xx.x]$ npm run update-error-codes
   ```
> If you get a "Could not download file" error, try reconnecting to the VPN.

If there are any updates (which you can confirm with a `git status`, the only files that should change are `/vuepress-site/data/event-types.json` and ``/vuepress-site/data/error-codes.json``), make sure to add and commit them.

   ```
   [okta-developer-docs release-20xx.xx.x]$ git commit -am "Updated event types catalogue"
   [okta-developer-docs release-20xx.xx.x]$ git push
   ```

At this point, you can create a PR for the release branch into the `master` branch (using the UI, as above), ask a fellow dev doc writer for approval, and wait for the Monolith deploy email sent from Ops.

### Deploy the Doc Release

Once you get the Monolith deployment notification, you can **Squash and merge** the PR into the Master branch. The documentation update(s) should be live within 20-30 minutes.

After you have merged the branch, there are a few final steps:

1. Delete the release branch you just merged by clicking the "Delete branch" button at the bottom of the PR.

1. You should also delete your local copy of that branch:

  ```
  [okta-developer-docs release-20xx.xx.x]$ git checkout master
  [okta-developer-docs master]$ git branch -D release-20xx.xx.x
  ```

1. Finally, if a branch does not already exist for the next Monolith release, you should create it now:

  ```
  [okta-developer-docs master]$ git pull
  [okta-developer-docs master]$ git checkout -b release-20xx.yy.y
  [okta-developer-docs release-20xx.yy.y]$ git push -u origin release-20xx.yy.y
  ```
  