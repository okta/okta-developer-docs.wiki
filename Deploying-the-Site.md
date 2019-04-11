Changes are automatically deployed from the `master` branch. We use a release branch to collect doc PRs that can't be pushed until the next release. If you have changes that can't wait until the next release, such as blog posts or critical doc bug fixes, use the hotfix process.

- [You are deploying the release branch](#you-are-deploying-the-release-branch-with-rn-and-release-related-changes)
- [You are deploying a hotfix change](#you-are-making-a-hotfix-change)

All changes must be merged into the `master` branch to be published. 

### You are Deploying the Release Branch with RN and Release-Related Changes
Use these steps to add your changes to a release branch.

#### Create a Release Branch
> Note: These steps assume that a release branch has not already been created. If it has, skip to step [Create a Working Branch off of the Release Branch](#create-a-working-branch-off-of-the-release-branch). 

Create a new branch for the release using the [Monthly Release Plan Calendar](https://oktawiki.atlassian.net/wiki/spaces/eng/pages/79825358/Monthly+Release+Plan+Calendar) to name the release. For example, a monthly release branch might be named **release-2019.04.0** and a weekly release branch might be named **release-2019.04.1**.

1. Ensure that your local `master` branch is up-to-date with remote:

 ```bash
   [okta-developer-docs branch]$ git checkout master
   [okta-developer-docs master]$ git pull origin master
 ```
2. Create the release branch:

```bash
   [okta.github.io master]$ git checkout -b release-branch-name
```
#### Create a Working Branch off of the Release Branch
Next you need to create your working branch for the changes that you want included in the release.

1. In the terminal, switch to the release branch if you aren't already there and make sure that you are up-to-date:

 ```bash
   [okta-developer-docs branch]$ git checkout release-branch-name
   [okta-developer-docs branch]$ git pull
 ```

2. Create a working branch from the release branch.

 ```bash
   [okta-developer-docs branch]$ git checkout -b working-branch-name
 ```

3. Make your changes inside the `packages/@okta/vuepress-site/` directory.

4. Confirm that VuePress builds a local version of the site by running `yarn dev` and then navigating to http://localhost:8080/documentation/. Check your changes.

```bash
   [okta-developer-docs branch]$ yarn dev
 ```
> Note: If you haven't installed yarn yet: 

```bash
   [okta-developer-docs branch]$ yarn install
 ```
#### Push the Working Branch to GitHub
After you are finished with your changes and confirmed that all is working and looking the way that it should locally, push your branch.

```bash
   [okta-developer-docs branch]$ git add .
   [okta-developer-docs branch]$ git status (make sure only what you changed is included in your commit)
   [okta-developer-docs branch]$ git commit -m "what you did"
   [okta-developer-docs branch]$ git push -u origin working-branch-name
 ```

#### Create a PR Against the Release Branch in GitHub
In GitHub, create a PR against the release branch.

1. Click ***New Pull Request*** or ***Create Pull Request***.
2. Select ***base: release-branch-name*** and then ***compare: working-branch-name***.
3. Add your reviewers to the pull request.
4. Assign the `doc release` label.
4. Click ***Create PR***.
5. Confirm that you only see the expected changes and that all the tests pass. 

### You are Making a Hotfix Change

Hotfix commits are merged in to the `master` branch. About fifteen minutes after it's merged, it's live on developer.okta.com (deployed via CI).

#### Contributor

1. Fetch latest from origin and create a new topic branch off of `source`:

    ```bash
    [okta.github.io source]$ git fetch origin
    [okta.github.io source]$ git merge origin/source
    [okta.github.io source]$ git checkout -b my-hotfix-branch
    ```
2. Make your changes inside the `packages/@okta/vuepress-site/` directory.

3. Confirm that VuePress builds a local version of the site by running `yarn dev` and then navigating to http://localhost:8080/documentation/. Check your changes.

4. After you are happy with your changes, commit them, push the branch, and create a new Pull Request. Leave the base branch as `master`.

5. Get it reviewed. When it passes the Travis test and is approved, it can be merged.

#### Reviewer

Verify that the only changed files are the files in `packages/@okta/vuepress-site/`, and the files that have been copied to root as a result of the `packages/@okta/vuepress-site/` changes.

## In case of problems with publication

If anything goes awry with publication, contact DevEx EEP.



