This style guide should be used for all documentation on the developer.okta.com site. It can also be used as guidance for writing developer blog posts.

> For any topic not covered here, we use the [Microsoft Style Guide](https://docs.microsoft.com/en-us/style-guide/welcome/). If you don't find it in either this guide or in Microsoft's, refer to the Chicago Manual of Style.

### Terms

When you're writing, be sure to use the correct terms!

-   GET vs List - use List when you are talking about getting more than one thing.<br>
    **Incorrect:** Get all Factor Profiles<br>
    **Correct:** List all Factor Profiles 

-   "OAuth 2.0": Use the full name and number, as opposed to "OAuth"
    (Unless you are referring to the endpoint `/oauth`).

-   "OpenID Connect": Use the full name unless you are referring to
    the endpoint `/oidc`. If using the full name becomes awkward in a
    topic, you can introduce the abbreviation on first use in the topic
    (ex. "OpenID Connect (OIDC)"), then use OIDC from then on in the topic. Use
    the full name in headings and titles.

-   "Property": Resources contain properties.

    -   Example: The User Resource has a `statusChanged` property.

-   "Resource": The objects our REST API returns. When you GET an Okta
    User, you are requesting a Resource.

-   "Sign in": Say "sign in" and "sign-in".

    -   Don't use "Login, log in, log-in, signon, sign on, or sign-on"
        > (If you spell out SSO, Single Sign-On is allowed)

    -   Use a hyphen when it's an adjective: "sign-in page"

    -   No hyphen when it's a verb: "sign in to the app"

-   "Social login": Use instead of social authentication.

-   "Style sheets": Don't use "stylesheets", it's definitely two
    words. Hence why the abbreviation is "CSS", and not "CS".

### Acronyms and Abbreviations

If an acronym/abbreviation needs to be defined, spell it out on first
use, then put the acronym or abbreviation in brackets after it: "Amazon
Web Services (AWS)" or "JSON Web Token (JWT)".

A lot of acronyms don't need to be defined though: JSON, HTTP, SAML,
etc. Use your judgment!

Solo file names should be capitalized: GIF, JPEG. But you shouldn't
capitalize file extensions when you're giving the full name of the
file: `example.js`

Examples:

-   "Output is logged to the console as well as to a JSON log file."

-   "You can upload any JPEG, BMP, or PNG file."

-   "Download package.json"

### Capitalization

Do not use capitalization randomly. Use lowercase unless there is a
specific reason for capitalizing.

#### Do Capitalize:

-   Proper nouns: Microsoft, San Francisco

-   Protocols, standards: OAuth 2.0, OpenID Connect

-   Languages, libraries and frameworks: Express, Spring, Node, Python

-   Okta Objects: You should capitalize the names of Okta objects, such
    as User, Application, etc. This helps when you're talking about
    modelling: "The Okta User resource is used to model your
    application's users."

#### Don't Capitalize:

-   Common nouns: The common instance of something ("A computer server"
    VS "A copy of Windows Server 2003")

-   Common technical terms: One example that comes up fairly often is
    "access token" and "refresh token". The OAuth 2.0 spec doesn't
    capitalize these, so why should we?

Note: Some product or feature names are composed of, or mostly composed
of, common nouns like \"Custom Authorization Server,\" or \"Okta
Authorization Server.\" To make the sentence read naturally, feel free
to use articles, even though they aren\'t supposed to go with proper
nouns. Let spoken language be your guide here.

### Dates

Use Microsoft Style if you have to mention a date. This is written "Month Day, Year": May 3, 2017.

### Formatting Text

In Markdown, we have limited options for formatting text:

#### Bold

Only use for UI elements: "Select the **People** tab of your Okta OpenID
Connect app and press the **Assign to People** button."

#### Italics

Can be used for emphasis, sparingly.

#### Monospace

-   Use for:

    -   Variable names and values

    -   Methods and functions

    -   Terminal commands

        -   "Run `DemoApplication` or start it from the command line
            using `./mvnw spring-boot:run.`"

    -   Filenames: `example.js`

#### Underline

_Never_ use underlining.

### Headings

To ensure that the heading levels are consistent, set **Request Parameters**, **Response Parameters**, **Request Example**, and **Response Example** headings to the H5 level.

### JSON Examples

Examples should be actual JSON requests to, and responses from, our server. You should _not_ ever be creating examples by hand. If you have any doubts about security/privacy you are free to modify the JSON examples once you have copied them, but they should always resemble real examples as much as possible.

### Markdown filename and folder format

Folder names and filenames should be all lower case and words separated by dashes.

### Order of Elements

Follow these best practices when possible:

-   List the condition before the action.

    -   Instead of: The Sign-In Widget turned black if you typed
        "Malfoyle" in the username box.

    -   Preferred: "If you typed "Malfoyle" in the username box, the
        Sign-In Widget turned black.

### Punctuation

-   Spaces: Use one space after periods, not two.

-   Apostrophes: Don't use apostrophes to form plurals of proper nouns, acronyms, and numerals. For example, the plural of FAQ is FAQs, not FAQ's. Don't pluralize single letters, symbols, or mathematical
    signs by adding an apostrophe and an "s".

    -   Incorrect: "Salesforce replaces unrecognizable characters with @'s."

    -   Correct: "Salesforce replaces unrecognizable characters with the at (@) sign."

-   To form the plural of a numeral, add "s" but no apostrophe: "Type
    three 2s."

### Tables

If you have columns with unbroken text, you can ensure your table won't
overlap the right-nav by adding this immediately after the table:

`{:.table .table-word-break}`

When listing properties in tables, list them in alphabetical order. You can paste the table items into MS Word and then hit the **Sort Alphabetically** button. Or you can get this VS Code extension: 

https://marketplace.visualstudio.com/items?itemName=Tyriar.sort-lines

### Define alt text for images/diagrams

Alt text is the written copy that appears in place of an image on a web page if the image fails to load on a user’s screen. This text helps screen-reading tools describe images to visually impaired readers and allows search engines to better crawl and rank a web site. Every image must have the img alt tag, per accessibility standards.

Some best practices for writing alt text:
- Describe the image and be specific - use both the image’s subject and context
- Keep text to less than 125 characters.
- Don’t start with “picture of” or “image of”
- Describe the image and be specific - use both the image’s subject and context
- Be clear that it's a diagram
- Be clear about what it's showing
- Don't repeat other text that already describes details of the change or UI
- Avoid describing items using words that indicate:
   - Size or relative sizes
   - Shapes
   - Colors
   - Location
   - Orientation
   - Texture

To specify alt text for an image in a markdown file, place the alt text in between quotes after the path:

`![Hook Call Steps Diagram](/img/hook-call-steps.png "Displays the sequence of steps in the Inline Hook flow.")`

### cURL Snippets

cURL snippets should resemble the following (which matches the type of output in Postman when you access Code > Generate Code Snippet > cURL):

```curl
curl -L -X POST "https://{yourOktaDomain}/idp/idx"
  -H "Content-Type: application/json"
  -d "{
    "stateHandle" : "{{stateHandle}}",
    "identifier" : "{{username}}"
}"
```