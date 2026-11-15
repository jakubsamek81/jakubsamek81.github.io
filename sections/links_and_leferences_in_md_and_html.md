# Links and References in Markdown and HTML

This section explains how to create links, navigate between sections,
point to specific elements, and organize Markdown documents with
metadata and tags. 

## 1. Basic links

### Markdown

Use `[link text](URL)` to create a hyperlink:

``` markdown
[NASA](https://www.nasa.gov/)
```

You can add an optional title, which many browsers display as a tooltip:

``` markdown
[ NASA website](https://www.nasa.gov/ "NASA")
```

Relative links point to files in the same project:

``` markdown
[Stellar evolution](stars/stellar-evolution.md)
[Observation guide](guides/observing.html)
```

### HTML

Use the `<a>` element:

``` html
<a href="https://www.nasa.gov/">NASA</a>
```

To open an external page in a new tab, use `target="_blank"` and the
recommended security attributes:

``` html
<a href="https://www.nasa.gov/"
   target="_blank"
   rel="noopener noreferrer">
    NASA
</a>
```

Relative links work in HTML too:

``` html
<a href="stars/stellar-evolution.html">Stellar evolution</a>
```

## 2. Links to sections: anchors

An anchor identifies a location in a document. A link containing a
fragment, such as `#stellar-evolution`, takes the reader to that
location.

### Markdown headings

Most Markdown renderers automatically create an anchor from each
heading:

``` markdown
## Stellar Evolution

Text about how stars change over time.
```

Link to it:

``` markdown
[Go to Stellar Evolution](#stellar-evolution)
```

A heading such as `## Life Cycle of a Star` commonly becomes
`#life-cycle-of-a-star`. Exact rules can vary between Markdown
platforms, so check the generated heading link when portability matters.

### Explicit HTML IDs

For predictable anchor names, assign an `id`:

``` html
<h2 id="stellar-evolution">Stellar Evolution</h2>
```

Then link to it:

``` html
<a href="#stellar-evolution">Go to Stellar Evolution</a>
```

In Markdown, embedded HTML can be used for the same purpose:

``` markdown
<a id="stellar-evolution"></a>

## Stellar Evolution
```

Usually, a normal Markdown heading link is simpler when linking to a
heading. Use an explicit ID when you need a custom or stable anchor
name.

## 3. Linking to a paragraph

Standard Markdown does not define a native syntax for assigning an ID to
an ordinary paragraph. Where the Markdown renderer permits inline HTML,
wrap the paragraph in a `<p>` element with an ID:

``` html
<p id="spectral-classification">
    Astronomers classify stars by their spectra and surface temperatures.
</p>
```

Link to it:

``` markdown
[Read about spectral classification](#spectral-classification)
```

The equivalent HTML link is:

``` html
<a href="#spectral-classification">Read about spectral classification</a>
```

## 4. Linking to a list item

Markdown has no standard syntax for assigning an ID to an individual
list item. One practical option is to place a `<span>` with an ID inside
the item:

``` markdown
1. Observe the constellation Orion.
2. Identify Betelgeuse and Rigel.
3. <span id="orion-nebula">Locate the Orion Nebula (M42).</span>
```

Link to that item:

``` markdown
[Go to the Orion Nebula item](#orion-nebula)
```

In HTML, you can assign the ID directly to the `<li>` element:

``` html
<ol>
    <li>Observe the constellation Orion.</li>
    <li>Identify Betelgeuse and Rigel.</li>
    <li id="orion-nebula">Locate the Orion Nebula (M42).</li>
</ol>
```

Then use:

``` html
<a href="#orion-nebula">Go to the Orion Nebula item</a>
```

## 5. Linking to a word or phrase

To target a particular word or phrase, wrap it in a `<span>` and assign
an ID:

``` markdown
The apparent brightness of a star is described by its
<span id="magnitude">magnitude</span>.
```

Link to the word:

``` markdown
[What is magnitude?](#magnitude)
```

The HTML equivalent is:

``` html
<p>
    The apparent brightness of a star is described by its
    <span id="magnitude">magnitude</span>.
</p>

<a href="#magnitude">What is magnitude?</a>
```

The browser scrolls to the element containing the ID. This does not
select or highlight the word; it simply makes that location a navigation
target.

## 6. Linking to a location in another document

A link can combine a file path with an anchor:

``` markdown
[Read about the Hertzsprung–Russell diagram](stars/classification.md#hr-diagram)
```

The target document might contain:

``` markdown
## The Hertzsprung–Russell Diagram

<a id="hr-diagram"></a>

The Hertzsprung–Russell diagram compares stellar luminosity
with surface temperature.
```

In HTML:

``` html
<a href="stars/classification.html#hr-diagram">
    Read about the Hertzsprung–Russell diagram
</a>
```

The target file must contain the matching ID or heading anchor.

## 7. IDs and good practices

HTML IDs can be assigned to many elements, including headings,
paragraphs, list items, table rows, and spans.

Examples:

``` html
<h2 id="planetary-orbits">Planetary Orbits</h2>
<p id="orbital-period">An orbital period is the time needed to complete one orbit.</p>
<li id="mars">Mars is the fourth planet from the Sun.</li>
<span id="perihelion">perihelion</span>
<tr id="earth-data">...</tr>
```

Good practices:

-   Each ID must be unique within its document.
-   Prefer short, descriptive, lowercase IDs.
-   Use hyphens instead of spaces, for example `orbital-period`.
-   Keep IDs stable if other documents link to them.
-   Use a fragment such as `#orbital-period` for a location in the
    current document.
-   Use `filename.md#orbital-period` for a location in another document.
-   Markdown renderers differ in how they handle embedded HTML. Check
    the result on the platform where the document will be published.

## 8. Table of contents

A table of contents (TOC) is a convenient way to navigate a long
Markdown document. It is usually made from ordinary Markdown links to
headings.

``` markdown
# The Solar System

## Contents

- [Introduction](#introduction)
- [The Sun](#the-sun)
- [The Planets](#the-planets)
  - [Terrestrial Planets](#terrestrial-planets)
  - [Giant Planets](#giant-planets)
- [Dwarf Planets](#dwarf-planets)

## Introduction

An overview of our planetary system.

## The Sun

The central star of the Solar System.

## The Planets

There are eight recognized planets.

### Terrestrial Planets

Mercury, Venus, Earth, and Mars.

### Giant Planets

Jupiter, Saturn, Uranus, and Neptune.

## Dwarf Planets

Examples include Ceres and Pluto.
```

Some platforms can generate a TOC automatically. Otherwise, maintain the
links manually and ensure that each fragment matches the target heading
or ID.

## 9. Reference-style links in Markdown

Reference-style links separate the visible text from the URL definition.
This can make documents with many repeated links easier to maintain.

``` markdown
Astronomy resources include [NASA][nasa] and
the [European Space Agency][esa].

[nasa]: https://www.nasa.gov/
[esa]: https://www.esa.int/
```

The label (`nasa` or `esa`) identifies a link definition. It is not an
anchor to a location in the document and is not a topic tag.

You can reuse a reference label multiple times:

``` markdown
Visit [NASA][nasa] for mission information.
You can also explore images from [NASA][nasa].

[nasa]: https://www.nasa.gov/
```

## 10. Tags and metadata

Standard Markdown does not define a built-in system for tagging or
categorizing documents. Writing `#astronomy` in a paragraph is just text
unless the application hosting the Markdown file gives it special
meaning.

Some Markdown-based tools support YAML Front Matter: a metadata block at
the beginning of a file, enclosed by `---` lines.

``` yaml
---
title: Stellar Evolution
author: Astronomy Notes
date: 2026-11-15
category: Stellar Astronomy
tags:
  - astronomy
  - stars
  - stellar-evolution
---
```

The Markdown content follows the metadata:

``` markdown
# Stellar Evolution

This document describes the life cycle of stars.
```

YAML Front Matter is an extension supported by tools such as static-site
generators and some note-taking applications. It is not interpreted as
metadata by every Markdown viewer. For example, a plain Markdown
renderer may display it as ordinary text.

In applications that support tags, tags can help group or filter related
documents. They do not automatically create links or navigation in
standard Markdown.

## 11. Tags, labels, anchors, and links: the difference

The key distinction is:

-   **Tags** describe what a document is about and can support
    topic-based discovery when the application provides that feature.
-   **Anchors** identify where a particular section or element is
    located.
-   **Links** let readers navigate to documents or anchors.
-   **Reference labels** are names used to define and reuse links; they
    are not topic tags.

## 12. Recommended approach

For a collection of astronomy notes or technical documentation:

1.  Use Markdown headings to structure each document.
2.  Add a table of contents to longer documents.
3.  Use ordinary Markdown links to connect related files.
4.  Use heading anchors for section links.
5.  Add HTML IDs when you need to link to a particular paragraph, list
    item, table row, word, or phrase.
6.  Use YAML Front Matter for metadata and tags if your publishing or
    note-taking platform supports it.
7.  Use reference-style links when the same external URL appears
    repeatedly.

This combination keeps Markdown readable while providing flexible
navigation. Remember that support for YAML metadata, custom HTML, and
automatically generated heading anchors depends on the application that
renders the Markdown.
