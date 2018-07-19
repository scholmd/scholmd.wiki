# Automating document generation

If you prefer to use an editor that does not integrate writing and compiling, you can easily automate the process using [Pandoc](http://pandoc.org) and [GNU Make](https://www.gnu.org/software/make/). Make, which was developed as an efficient aid for compiling software, provides an elegant solution for converting Markdown documents to other formats as well.

Make reads "recipes" from a file called _Makefile_. The file should be located in the working directory. The format is simple, for example:

    document.pdf: document.markdown
    	pandoc -o document.pdf document.markdown

The first line specifies what file should be produced (the _target_) and what files are needed to produce it (the _prerequisites_). The lines that follow are the commands to produce the file. **Note:** The commands must be preceded by a single TAB character, not spaces or anything else. Make does not understand any other format.

Now, to run this recipe, simply call `make`:

    $ make

Unless otherwise specified, Make executes the first recipe. It will echo the commands as they are run and produce the desired output file. If you run `make` again without changing the Markdown file, Make notices that the file is still the same, and will not compile it again.

You can add more recipes to the Makefile to accomodate different output formats, for example:

    document.pdf: document.markdown
    	pandoc -o document.pdf document.markdown
    
    document.html: document.markdown
    	pandoc -o document.html document.markdown

To create the HTML version of your document, you would need to specify the target:

    $ make document.html

By creating a recipe that has both PDF and HTML versions of the document as prerequisites, you can combine the two recipes:

    all: document.pdf document.html
    
    document.pdf: document.markdown
    	pandoc -o document.pdf document.markdown
    
    document.html: document.markdown
    	pandoc -o document.html document.markdown

Now, simply calling `make` will generate both PDF and HTML documents in a single call.

By using Make to convert your Markdown documents, you can easily automate and document the generation of various output formats.

Make has many more features. This small tutorial is just to get this page started.

## Makefile tutorials

- http://mrbook.org/blog/tutorials/make/