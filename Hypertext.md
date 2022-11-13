> Sources: 
> - [Michael Dubakov presents an overview of 80s hypertext tools](https://fibery.io/blog/hypertext-tools-from-the-80s/)
> - [On the Guide system](https://mprove.de/visionreality/text/2.1.9_guide.html)

### Early systems

20s: iirc, in France, a system with microfilm and punchcards was used where the punchcard would link to another page.

40s: Memex specifies Links and Trails, and the activity of _trailblazing_, creating paths and webs across files. [Nielsen 1995] associates the latter activity with early web amateur Homepages.

## Links

![](https://media.nngroup.com/media/editor/2012/10/31/guide-screenshot.png)

In **Guide (1982)**, the mouse cursor indicates whether clicking a link would jump to, pop-up, or expand/collapse its reference. Interestingly, users were not confused by this generous choice.

![](https://media.nngroup.com/media/editor/2012/10/31/guide-cursor-shapes.gif)

- Jumping, in combination with a dedicated back[track] button is the default behavior of the www today, but in _Guide_, it was the least popular.
- Popups are no longer what they used to be
- Expand/Collapse ("inline replacement") can be implemented with a `display:inline;` custom element that loads the transclusion. A preloaded variant is the `<details><summary>` tag in Html. A generalisation of this behavior is Ted Nelson's _Stretchtext_.
- A fourth, "Action" button was added later to play videodisk frames.

Cards in _Guide_ are windows containing scrollable content.

**KMS (1983)** was more similar to today's web as it would display pages ("frames") either full-screen or 2-up. "KMS does not provide an overview diagram but instead relies on fast navigation and a hierarchical structure of the nodes." ([Nielsen 1995](https://www.nngroup.com/articles/hypertext-history/)). Like wiki, dead links create new nodes. The background of the screen acts as a `back` button. A `home` link is always available, leading to a unique portal node.

**Hyperties (1983):** "The Interactive Encyclopedia System" lets users highlight a link by jumping with the arrow keys ("jump keys"). Like today's wikipedia does on hover, it would display a short "Definition" at the bottom of the screen instead of directly following the link to a new location. Hyperties Links do not separate anchor-text and destination, making it less flexible than the other systems.



![](https://fibery.io/blog/static/9bd7818db06cbaf9a463af50d346c195/1134b/notecards1.png)
**NoteCards (1984)**

- NoteCards was implemented in LISP and was thus very adaptable. For example, there were more than 50 types of cards (data structures) in the wild.
- Nodes are windows ("cards") which is a clutter nightmare. 
- A links is tagged by a user-defined label, each having being represented by a different line-style within the "Browser" window:
![](https://fibery.io/blog/static/adaf03e425212dbcb7f05a9301401a28/39d76/notecards3.png)


## Webs

Hypertext systems are based on [the Graph data type](Graph) as opposed to the more ubiquitous tree we know from DOMs and wikis. Extensions to the tree, such as facet classification schemes or unidirectional links blur the line towards the Graph. Some systems expose a zoomable graph-view (Intermedia, miro) while others (KMS, HyperCard, www) rely on horizontal cues and navigation facilities at a fixed zoom level. 

![](https://fibery.io/blog/static/88d69e575da7189cc539f4c1c0c6bb77/41870/intermedia2.png)

![](https://fibery.io/blog/static/fa9305b716ad69404cfd6c19f63b4bdc/76a99/intermedia1.png)
**Intermedia (1985):** Reading and authoring in the same mode; bidirectional links; apps for timelines, diagrams, text, animation, etc.

- Links are stored orthogonally to objects in a 'Web' file. Only one Web can be open at a time. This was because the target audience of _Intermedia_ was student groups who would work on a shared set of documents, individually adding annotations and cross references.
- Networked, with a 4x4 [permissions](https://github.com/upsiflu/zine/blob/main/public/Intermedia-1989-Permissions.png)

[Watch demo of the 1989 version on Youtube](https://www.youtube.com/watch?v=bGGxdF0Pn4g&ab_channel=VisualAnalyticsResearchTeam)

## Relations

Links in _Intermedia_ connect anchors, not nodes ("documents"). They are bidirectional and symmetric.

![](https://media.nngroup.com/media/editor/2012/10/31/intermedia-web-view.png)

Top window: A manually created Overview document with, by convention, the title in the center of a circular mind-map like link web.

**ENQUIRE (1980)** by Tim Berners-Lee was a wiki-like intitution-wide database where links were [bidirectional and typed](https://en.wikipedia.org/wiki/ENQUIRE#Differences_to_the_World_Wide_Web):

Relationship |	Inverse Relationship
------------ | ---------
made         |	was made by
includes     |	is part of
uses         |	is used by
describes    |	is described by 

## Scripting

**HyperCard (1987)** allows to associate rectangular buttons with arbitrary actions, including computed jump destinations. Buttons are not inline with text but occupy a third layer:

![](https://media.nngroup.com/media/editor/2012/10/31/structure-hypercard-objects.gif)

![](https://media.nngroup.com/media/editor/2012/10/31/hypercard-sample-screen.gif)

It was bundled with Apple PCs and contained a large library of icons and pictures.

## Scale and Interoperability

In 1984, Berners-Lee felt that ENQUIRE had failed because link creation required destination document write access. Additionally, it was impossible to link external resources. 

![](https://www.w3.org/MarkUp/tims_editor)
**HyperMedia Browser/Editor (1991)**: It only supported editing of local files.

As we know, the [world-wide] web developed into the "web platform". Including [over 100 js APIs and over 1000 global objects](https://developer.mozilla.org/en-US/docs/Web/API), lots of semi-deprecated tags with lots of semi-useless properties, infinite quirks for every combination of browser and device plus an interesting reliance on interpreting malformed Html and js consistently (thereby introducing implicit standards in addition to the standard); uncountable frameworks, meta-frameworks, meta-meta-frameworks, meta-languages that compile to languages, idioms and modes within js (e.g. strict, es6-modules...), browser plugin ecosystems, formats, it is the largest system ever built. 