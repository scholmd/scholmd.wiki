Papers, reports and scholarly documents need information that provides basic metadata: title, authors, institutions, etc. There is discussion of some of the requirements for Scholarly Markdown in a [blog post by Martin Fenner](http://blog.martinfenner.org/2013/06/29/metadata-in-scholarly-markdown/), and I wanted to discuss this further. There are two goals of the metadata, to allow for formatting of the paper, and to supply the information to machine readers of the document.

The standard way of adding metadata to markdown is through a YAML metadata block at the start of the file. The core information is the title and authors, and ideally the metadata should be able to specify enough information to recreate the citation of the article or report.  The recommendation is that the accepted YAML should follow the YAML used by the Citation Style Language.  A schema for the data is specified here: https://github.com/citation-style-language/schema/blob/master/csl-data.json, and this makes a comprehensive starting place.

Taking this lead, a simple YAML header for a scholarly markdown document  might be:
```
 ---
 type: article
 title: Common dolphin *Delphinus delphis* bycatch in New Zealand commercial trawl fisheries
 author:
  - family: Thompson
    given: Finlay N.
  - family: Abraham
    given: Edward R.
  - family: Berkenbusch
    given: Katrin
 ---
```







