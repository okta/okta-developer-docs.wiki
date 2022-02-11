Our [guides](https://developer.okta.com/docs/guides/) center around specific use cases, and describe the steps that you would take in order to fulfill those use cases. They are broken down by steps and usually can be displayed with embedded information that shows further information about performing that step in a particular language or framework.

## Adding and editing pages

Documentation pages are stored as Markdown files in the `/packages/@okta/vuepress-site` directory.

As an example, lets say you want to edit the [Users API](https://developer.okta.com/docs/reference/api/users/) page. The public path of this page is `/docs/reference/api/users/`. To edit this page, you would navigate to `/packages/@okta/vuepress-site/docs/reference/api/users/index.md` and edit that Markdown file.

An `index.md` file in a directory like `users` will be served as `/users/` when the site is live. If you name the file anything other than `index.md`, you will need to include `.html` in the URL when you view the page in your browser.

For a link to a new Concepts or Reference page to be included in the site's left side navigation bar, you need to edit the file that controls that navigation bar. See [Left Side Navigation](https://github.com/okta/okta-developer-docs/wiki/Style-Guide#left-side-navigation).

More information about writing content for VuePress can be found in our [VuePress Authoring Guidelines](https://github.com/okta/okta-developer-docs/wiki/VuePress-Authoring-Guidelines). There you will also find our [Style Guide](https://github.com/okta/okta-developer-docs/wiki/Style-Guide).

## Directory Structure

Every guide is based in a subdirectory under `packages/@okta/vuepress-site/docs/guides/`.  The subdirectory name is used in the url for the guide, so follow best practices for URLs (human-readable, lowercase, no spaces, no special characters other than '-'). For example:
`packages/@okta/vuepress-site/docs/guides/name-of-guide/name-of-framework/name-of-section`

The `docs/guides/index.md` file contains the overall meta-data for all the guides in the [front matter](https://github.com/vuejs/vuepress/blob/master/packages/docs/docs/guide/frontmatter.md). This file contains the ordered list of guides offered and the ordered list of "featured" guides for the main Guides page. (TODO: Move content from GuidesOverview to this index.md file) If a guide is not listed in this file, it IS on the site but is NOT linked to.

Each guide directory will have a number of section subdirectories.  These are used in the urls for each section of the guide, so follow best practices for URLs in naming these directories.  Each guide directory has an `index.md` file that holds meta-data for the guide, notably the ordered list of section directories. Any section directory not listed can be accessed on the site but will not be linked to.  Each section directory has an `index.md` file that holds the Markdown content for that section. For example: `docs/guides/name-of-guide/name-of-section/index.md`

If a guide section has framework-specific content, you can use `<StackSelector snippet="SNIPPET-NAME"/>` where `SNIPPET-NAME` is a section-specific indicator of your choice.  This does NOT appear in a url, but please follow common filename conventions.

Content for the StackSelector snippets are found in `docs/guides/NAME-OF-GUIDE/NAME-OF-SECTION/NAME-OF-FRAMEWORK/SNIPPET-NAME.md` files.

## Constructing a new guide

### Steps

1. Create the guide directory
2. Create the guide index.md
3. Create a subdirectory for every section
4. Put your Markdown content into the `index.md` file for each section subdirectory
5. For any snippets you declare, create the `NAME-OF-FRAMEWORK/NAME-OF-SNIPPET.md` files in the section subdirectory
6. Make sure the `index.md` file for the section includes the title of the section
7. Make sure the `index.md` file for the guide includes the title for the guide and the list of all section subdirectories (in order)
8. Make sure the main guides `index.md` file lists your guide in the desired position in the order

### Using the StackSnippet tags

Many guide sections have one or more areas of framework-specific content. This can be code, instructions, or a mix of the two. When a guide section has a need for such content, there are several types of StackSnippet tags that you can use to display framework-specific text. When rendered, a drop-down menu appears at the top of the page to allow you to choose between the platform-specific instructions you want to show.

![Screenshot 2022-02-11 at 18 52 04](https://user-images.githubusercontent.com/87396614/153652423-237e3268-63eb-42db-92f3-94e9d713807c.png)

The StackSnippet tag is added to the `index.md` content where you want some framework-specific content to appear. Then create the relevant content in `NAME-OF-FRAMEWORK/SNIPPET-NAME.md` files for every relevant framework.

File structure example:

[[images/Filestructure.png]]

***
Example stack sections in the `index.md` file that is within the `main` folder that also contains the language folders. This index file contains the shared content for the guide.

Blah blah block snippet here:<br>
`<StackSnippet snippet="snippetName" />`<br>
<br>
Blah inline snippet is here `<StackSnippet snippet="snippetName2" inline />` blah blah blah<br>
***

#### StackSelector tags

You should no longer use the `StackSelector` tag in your page content — this was previously used to select where to display the drop-down platform choice menu, but the site now uses this tag internally to automatically display the drop-down at the top of stack selector pages. Use StackSnippet instead to display your platform-specific snippets.

#### StackSnippet tags

Use `StackSnippet` tags when you want to display a snippet of text (either block-level or inline). 

The following are the current StackSnippet tags:

* `<StackSnippet snippet="nameofmdfile" />` - displays block-level text with no block border.
* `<StackSnippet snippet="inlineSnippet" inline />` - displays inline text.

Examples of inline text and block-level text:

[[images/Stacksnippetex.png]]

#### List of items to select

The list of items inside the drop-down doesn’t necessarily have to be platforms or frameworks, although we recommend using stack snippets for this purpose, for consistency. There are a few exceptions to be found on the site, for example on [Implement authorization by grant type ](https://developer.okta.com/docs/guides/implement-grant-type/authcode/main/) you'll see Authorization Code, Authorization Code with PKCE, Client Credentials, and so on.

To add a selector item, go to the following file: /packages/@okta/vuepress-theme-prose/util/frameworks.js<br>

* Edit the `const COMMON_NAME_TO_FANCY_NAME` array to contain your subfolder name ↔︎ display name mapping.<br>
* Edit the `const COMMON_NAME_TO_ICON_NAME` array to contain your subfolder name ↔︎ display icon mapping.<br>

> **Note**: Talk to a person from design, such as Alex Cohen, to get an icon created if there isn’t currently an icon that you need.

#### Hiding the stack selector

There are occasions where you'll want to hide the stack selector drop-down. For example, our [external identity provider pages](https://developer.okta.com/docs/guides/identity-providers/) are created using stack snippets, but we wanted to show the options in the left-hand tree nav and not have them in a stack selector.

To hide the drop-down, include the following property definition in the front-matter of the main index.md file that the StackSnippet tags are included in:

```
showStackSelector: False
```

### Writing framework-specific content

Each guide should have the same list of frameworks for all StackSelectors in all sections of that guide. However, each individual guide can have a distinct list of frameworks that does not have to be the same as other guides. For example, a mobile guide might have `ios`, `android`, and `reactnative` frameworks, while a front-end web guide might have `react`, `angular`, and `vue` options.

The framework names in the directories should be entered using lower case and without special characters.  The list of frameworks supported with icons and human-readable names are:

* android
* ios
* reactnative
* xamarin
* angular
* preact
* react
* vue
* go
* node
* java
* php
* python
* spring
* dotnet
* dotnetcore
* aspnet
* aspnetcore

## Theme and Plugin Contribution
The theme and plugins are in separate packages from content. All of the theme files live in `/packages/@okta/vuepress-theme-default`. See that package's readme for more info.