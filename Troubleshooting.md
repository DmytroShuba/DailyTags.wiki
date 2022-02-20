This page answer some common questions and problems regarding the usage of DailyTags library.

<br />

#### How do I use DailyTags with Java?
DailyTags is not compatible with Java as Jetpack Compose doesn't support it.

<br />

#### Can I render Markdown in Android Views?
The library does not support Android Views for now and is made for Jetpack Compose exclusively.

<br />

#### How do I render an image, table, checkbox, etc.?
DailyTags cannot custom UI elements yet. See the list of [supported features](https://github.com/DmytroShuba/DailyTags/wiki/Supported-features). It works with text content only for now.

<br />

#### The parser confuses rules!
When processing text content DailyTags parser takes rules in their order in the list.
For example, let's say you have the following content:
```
<a> hyperlink </a>
> A quote
```
If you have a rule to parse `> content` segment and it goes BEFORE `<a> content </a>` then whenever parser sees `<a> content </a>` it will first get the rule that parses `> content` cases and ruin the result.

**Order matters.**

<br />

#### Getting an error while parsing plain text
Plain text also requires its own rule to be parsed correctly. Add it last so parser doesn't confuse it with other tags.