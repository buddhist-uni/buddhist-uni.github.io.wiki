## Introduction

After a work is [accepted](https://buddhistuniversity.net/COLLECTION_POLICY/) for inclusion in the [Drive Library](https://drive.google.com/open?id=1RJi6bEXa25zizGdsm5evCycYuY6a2D8r), it will need to be coded up for addition to the website.

This is done by adding a new markdown file to the [`_content/`](https://github.com/buddhist-uni/buddhist-uni.github.io/tree/main/_content) folder in our repository. This guide will walk you through how to write one of those files.

## Category

The first thing you'll have to determine is whether the item has been added to the library already! Try [searching for it](https://buddhistuniversity.net/search/) first to make sure it has yet to be added before continuing on.

Once you've confirmed that it needs to be added, you'll then have to consider what _kind_ of item is it?

The library has [nine](https://buddhistuniversity.net/content/) content categories, which are the subfolders of the main `_content` folder:
1. articles
2. av
3. booklets
4. canon
5. essays
6. excerpts
7. monographs
8. papers
9. reference

These break down as follows:

- Audio/Visual material goes into "av".
- Canonical works (e.g. suttas) go into "canon".
- Self-published books are "booklets"
- Books with professional publishers are "monographs"
- Self-published writings shorter than a book are called "essays"
- A part of a single-author book is an "excerpt"
- A work published in a journal or periodical is an "article"
- If it was published in an edited volume, that's a "paper".
- "Reference" is basically anything else (websites, apps, tools, etc)

Simple! 😁 

## String Types

There are two kinds of strings in our files: **slugs** and **literals**.

**Slugs** are all lowercase [a-z0-9-]+ and don't contain spaces or special characters. They are used as filenames and as IDs for different files to refer to one another. For example, `course: tranquility-and-insight` [in a piece](https://github.com/buddhist-uni/buddhist-uni.github.io/blob/878a323a92ff8851630b56ebe4b8e1a3a579b0e1/_content/canon/mn128.md?plain=1#L7) will link that work to [the `/courses/tranquility-and-insight` course](https://github.com/buddhist-uni/buddhist-uni.github.io/blob/main/_courses/tranquility-and-insight.md). By convention, we don't put slugs in quotes to show that they aren't literal strings but are rather references to other "database" objects.

**Literal strings**, by contrast, are wrapped in `"` quote marks and will be displayed or used exactly as written. For example, `editor: "Anna Wintour"` will display her name exactly like that in the work's bibliographic information.

Note: Numbers in frontmatter fields are also never put in quotes. For example, `minutes: 5`. But ranges are. For example, `pages: "5--9"`

## The Filename

Once you've decided which subfolder your new item belongs in, your new entry will need a name.
The filename is important as Jekyll will use the name to generate the URL for the item.

Library item filenames should be a slug in the form: `work-title_author.md`. The entire filename must **not** contain spaces, apostrophes, quotes, uppercase letters or unicode characters. It must be entirely lowercase with hyphens and contain at most one underscore.

- The `work-title` portion should usually not start with stop words like `a-` or `the-`
- The author's name should come after an underscore, in `last-first` format
- Works with two authors should just list their last names `last1-last2`
- `-et-al` should be added at the end for works with more than two authors: `last1-et-al`
- authors with entries in the [`_authors`](https://github.com/buddhist-uni/buddhist-uni.github.io/tree/main/_authors) folder should use that author slug (e.g. just `some-title_appleton.md` instead of `some-title_appleton-naomi.md`)
- The file name must end in `.md` to tell Jekyll that this is a markdown file.

## The template

Whenever I make a new entry, I first use this template as the body of the new file:

```markdown
---
title: ""
authors:
  - 
subcat: 
editor: ""
translator: 
external_url: ""
source_url: ""
drive_links:
  - ""
file_links:
  - ""
formats: []
status: featured
course: 
tags:
  - 
year: 
month: 
olid: 
oclc: 
journal: 
publisher: 
address: ""
volume: 
series: 
number: 
from_book: 
booktitle: ""
pages: "--"
chapter: 
minutes: 
---

> pull quote

Description

```

Don't worry!
You won't need to fill in most of these fields!
Having a template just means that you won't accidentally forget or mistype a field.
You should remove any fields this work doesn't need.

Let's go through this template one line at a time to understand it.

### Frontmatter `---`

The first line contains exactly three hyphens.

This tells Jekyll that what follows is Yaml-formatted [frontmatter data](https://jekyllrb.com/docs/front-matter/).

If you aren't familiar, see [this guide](https://www.cloudbees.com/blog/yaml-tutorial-everything-you-need-get-started) for more information about Yaml [syntax](https://yaml.org/spec/1.1/).

### Title

The title of the work.
This field is **required** for all items in the library.

If a word in the title needs to be italicized, add an asterisk before and after it:

```yaml
title: "The Meaning of *sati*: Memory or Mindfulness?"
```

If a title contains a double quote, escape it with a slash:

```yaml
title: "What is the \"Best\" Meditation Technique?"
```

(OR use Unicode `“fancy”` quotes, which don't need to be escaped)

Always use a colon `:` for subtitles, never a dash.

### Authors

This is a yaml list of author objects.

An author object is either:
1. A quoted string containing the name of the author (e.g. `"J. R. R. Tolkien"`)
2. The slug of an `_author/` file (e.g. `bodhi` for Bhikkhu Bodhi)

To check if an author already has an entry, check [the authors list](https://buddhistuniversity.net/authors/) on the site. Their name will link to e.g. `https://buddhistuniversity.net/authors/bodhi`: the last part of that URL will be the author's slug.

If there are more than five authors, add ` and others` to the end of the fourth author, for example:

```yaml
authors:
  - bodhi
  - sujato
  - "S. B. Else"
  - "Another Author and others"
```

Initials in names should end in a dot and a space (e.g. `"P. F. Chang"`) and non-slugified names should use capital letters UNLESS the author explicitly prefers otherwise (e.g. `"ee cummings"` or `"bell hooks"`).

If the work has no auther (a sutta, for example), erase the authors field entirely and just fill in e.g. `translator: ` or `editor: ` instead as appropriate.

### Subcat

This field can be one of the following values:
thesis, poetry, podcast, music, film, course, or fiction.

If none of those is applicable, this field should not be included.

### Editor and Translator

These fields each take one author object as above.

If there are multiple editors, put them into one long string separated by " and ". For example, `editor: "Bugs Bunny and Daffy Duck and Porky Pig"`

### external_url

This is the main link to where to find the item online.

The external_url link must be:
  - to the actual item itself, not to e.g. a review or another library's metadata page about the item
  - https
  - freely accessible to the general public (not paywalled)
  - not to a known piracy website (scribd, annas-archive, oceanofpdf, etc)

It should link to the best available version, even if that's not the publisher's own.
Academia.edu links should only be used if there's nothing better.

Note that links to Google Drive don't go here. They have a dedicated field below.

If the work is a closed-access monograph, unavailable for free online, this field should be excluded.
Other categories (such as `articles`), should almost always be freely available somewhere online
because I had to have gotten it from somewhere! 

### source_url

The canonical url (e.g. from the original publisher or author) may be undesirable if it's a redirect (such as a DOI), a confusing webpage, a low-quality PDF, grouped together with other content, served only over http, etc.

In such cases, the canonical url (or similar) should be put in "source_url" and the better url should be placed in external_url if one is available.

If you find a third URL for the item, you may put that in `alternate_url: `

### Drive Links

This field is a list of Google Drive links to the item in question.

Usually there will only be one link (to the provided PDF), but the list format allows for multiple links if the work is available in multiple `formats` (see below).

### File Links

If the file is hosted directly by OBU, its file handle will appear here.

### Formats

This array tells the formats of the Drive and file links above.
By default, this is `formats: [mp3]` for `av` works and `formats: [pdf, epub]` for everything else.

Erase this template line if you're okay with the defaults. Note that if the formats list is longer than the drive_links list, the additional formats are ignored.  So if you have a single pdf link, the default `formats` list is fine, and the field can safely be excluded.

### Status

Works of especially high quality which you thoroughly enjoyed and highly recommend to anyone interested in the given topic, such works should get `status: featured`.
For most works, however, simply erase this line.

### Course and Tags

The `course: ` field gets the slug of the _tag or _course that this piece of content primarily belongs to (i.e. the folder it's in in Google Drive).

The `tags: ` list contains the _tags (or slugified keywords) that this work could also be used to introduce.

For example, an article about monks in Thailand helping the poor might get `course: engaged` to mark it as primarily about "Engaged Buddhism" and `tags: [thai]` to show that it might also fit in an introduction to Thai Buddhism.

Tags should primarily be _tag slugs from the tag ontology. See the tag ontology document for more details about all of our tags.

A work should not usually be tagged with both a tag and that tag's immediate parent or sibling.
For example, a work about `thai` Buddhism is obviously also about `theravada` and a work about `philosophy` is clearly also about right `view`. Just one of these neighboring tags will suffice.
Similarly, wanting to tag a work with siblings (e.g. `east-asian` and `tantric`) is a good sign to consider the parent tag instead (in this case, `mahayana`? Maybe `mahayana-roots`?).

Do not simply spam tags. Be very thoughtful about what tags you include. Consider whether this piece would really fit in well in an undergraduate course introducing the topic you want to tag. For example, not everything that mentions art should be tagged with `art`. Only items that truly belong in an introductory art appreciation class should get `art`. Many pieces, that really only fit into one `course`, don't get any `tags` at all, and that's okay. It's better to have too few tags than too many. We're trying to be a carefully curated teaching library, not a comprehensive library.

You may occasionally add tags that aren't yet real slugs if the work is specifically about something not currently in the ontology (e.g. `networking`). Such keywords help identify topics for future addition. When doing so, do keep in mind the slug naming conventions (e.g. `portugal` for the country, `portuguese` for Buddhism there, and `portuguese-language` for their _linguagem_).

### Year and Month

When the work was **first** published, approximately.

The year (e.g. `year: 2013`) is **required for all** items.
If it's unknown, make an educated guess and add a yaml comment explaining what you know, for example:
```yaml
year: 1999 # sometime 1995–2003
```

Month is the first three letters of the month name in lower case, e.g. `month: sep` if known. This field is not required if the month is unknown.

### OLID

This is an [OpenLibrary](https://openlibrary.org/) Edition ID.

We use the OpenLibrary [API](https://openlibrary.org/dev/docs/api/covers) for monograph covers.
If you're adding a new book and want it to have a pretty picture of the cover, find (or add, if you can) the book on [OpenLibrary](https://openlibrary.org/search).
Copy and paste the OLID for the edition with the nicest cover to this field and the cover will magically appear on the site. 🪄

### OCLC

This is the [WorldCat](https://www.worldcat.org/) identifier, used specifically for copyrighted monographs so that we can give the user a WorldCat link instead of an `external_url`.

### Journal

The periodical that an article was published in.

This field is used if and only if the item is an `article`.

Journal can be a [_journals](https://github.com/buddhist-uni/buddhist-uni.github.io/tree/main/_journals) slug (e.g. `journal: jjrs`) or a string (e.g. `journal: "Good Housekeeping"`) if the journal isn't in the _journals folder.
See [the full list of journals on the site](https://buddhistuniversity.net/journals/) to check if a journal has an entry or not. The links on that page will have the journal slug at the end of their href.

### Publisher and Address

The company or organization which published a work.

Required for monographs, it must be absent from booklets. For papers, it must be included if using `booktitle` and must not be included if using a `from_book` link to a monograph slug (in which case, the publisher will be pulled from the monograph's entry).  The publisher field is optional for the other categories, but should be included where it makes sense.

Publisher can be a slug (`bps`) or a string (`"Acme Corp"`).
See [the `_publishers` folder](https://github.com/buddhist-uni/buddhist-uni.github.io/tree/main/_publishers) or [the list of publishers on the site](https://buddhistuniversity.net/publishers/) for the list of possible publisher slugs.

If a publisher is specified as a string, you should also provide an "address" which is simply the city or country where a work was published, e.g. `address: "New York"` The address field may be omitted, though, if unknown.

### Volume

If you know the volume number for the journal issue, supply it here. Volume must always be a number, never a name or Roman Numeral or any other string, in keeping with the bibtex format.

### Series

This is a slug to a `_series` object, used to tie N, numbered items together.

First, create a `_series/` file for the series as a whole, then add all the items in that series, setting `series: my-new-series`

`series` is not used for e.g. The Pacific World Journal's "New Series".  (In that case specifically, I use `volume: 2`)

### Number

This is either the number in the series or the number in the volume.

This field is required if `series` is present, optional otherwise.

This field must always be a positive integer if it's included.

### Book

`papers` and `excerpts` must have either `booktitle` OR `from_book` set.

`from_book` takes a `_content/monograph/` slug and `booktitle` takes a simple string.

### Pages

Either a page count or a page range.

If this is a journal article or book excerpt, specify the page range in the format `pages: "5--24"` (yes, with two hyphens `--`).

For other written works, specify the number of ~A4-sized pages it would take to print the work.
For example, a 100-page, A5-sized booklet should have `pages: 50`

This field is required for all works other than `reference`, `av` and `canon`.

### Chapter

The chapter number for an excerpt or paper if known.

### Minutes

The duration of an Audio/Video recording.

This field must be a whole number of minutes and is required for all `av` items.

### Frontmatter end `---`

This line tells Jekyll that the Yaml data is over and we're ready to start supplying the page's main Markdown content.

## The Markdown description

The typical item in the library starts with a catchy pull quote from the work and then has a description of the work, in the form:

```markdown
> It was the best of times,
it was the worst of times...

> The central argument I'm making in this article is that to understand these phenomena we have to see them as emerging from that particular history.

In this article about describing the topic in a different way than above,
the author answers this import question the reader has probably had before.
In taking the examples she does, the author demonstrates how the phenomenon in question works 
and why we should see the effects today as the results of those causes.

I recommend skipping section 2, as she makes some significant errors there and it isn't necessary for understanding her larger point.
```

Crafting this markdown is more art than science, but know that only the first paragraph will get featured on the tag pages and the whole thing will be visible on the content permalink pages.
The first paragraph should thus be intriguing and gesture pithily towards the main theme of the work.
Keep lead pull quotes tight—ideally 1–3 sentences (around 50 words) so they read cleanly on tag pages.
Feel free to trim verbal filler, repetition, and tangents aggressively with `[…]` to bridge straight from setup to punchline.
No need for ellipsis if trimming out parentheticals.

Favor quotes that capture a vivid, concrete "aha!" moment of insight or example or a surprising connection over dry summaries or "In this article, I will..."s.

You should include multiple such pull quotes if you find them.
Longer works or meandering essays about multiple topics especially deserve multiple pull quotes to illustrate the arc of the work.
It's easier to remove extra quotes than to find and add new ones, so err on the side of including too many in your first draft and let me trim in review.

After the pull quotes, usually give a short description of the work.
If the pull quotes contain e.g. the thesis statement from the abstract and it summarizes the work well, the prose description may be omitted.

Your description of the work should be one or two sentences and should primarily describe what you hope a student will take away from reading this work.
It should state clearly what the work is, what it's about, and make it clear why the reader should care.

OBU voice is a colleague casually but thoughtfully giving their honest review of the work to e.g. an educator wondering whether to assign it in their course or an undergraduate wondering if they should read it for their thesis.

The description should not read like publisher jacket copy.
Avoid marketing hype ("groundbreaking," "magisterial," etc) unless genuinely warranted.
Avoid blurb clichés people wouldn't actually use such as "tracing," etc.
State plainly what the work does, what kind of student or course it's suited for (e.g., accessible intro vs. jargon-heavy specialist study), and any notable caveats, limitations, or creative uses for the work in the classroom if any.

Because the `tags` are a controlled vocabulary and are used conservatively, your description is also the place for putting keywords.
After drafting your description, take a moment to reread it along with the tags and if there are any important keywords or names or concepts or synonyms missing that the work is about,
see if there's a natural way to include those additional search terms into your description.
Err on the side of readability, though, and only add keywords if someone searching that keyword would be happy to discover this piece (i.e. there's no need to add historical figures that the work only mentions in passing).

Below the quotes and summary / description paragraph is the place to add miscellaneous notes, such as important context about the work's creation or reception, links to closely related works or noteworthy responses, your personal reflections on the work, any significant mistakes you spotted in the work, any suggestions for how to teach with this work, etc.
Most works don't need such notes, but this is where to place them if you have them.

This markdown is processed into HTML by Kramdown.
If you're unfamiliar, [here is their syntax documentation](https://kramdown.gettalong.org/quickref.html).
Because single newlines are treated the same as spaces by Kramdown,
you can add a single newline at the end of each sentence or long clause
to make the markdown source easier to read
and easier for git to track.

OBU house style is to include pinyin tone marks in our Chinese transliterations. For Thai, use the Paiboon transliteration style. For all such languages (Burmese, etc) with non-Roman characters, include the traditional characters where possible for our multi-lingual patrons to read and search.