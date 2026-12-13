# Learning about Linux Documentation

## The main sources of Linux documentation are:
- The Man pages
- GNU info
- help command
- Distribution specific Documentation

## The Man pages
The man program searches, formats, and displays manual entries. Because many topics carry a lot of detail, the output is piped through a pager program (usually less) so you can read it one screen at a time, nicely formatted for the terminal.
- Example Command:
```
man ls
```

## GNU info System
Where a man page is essentially one long scrollable document, an Info manual is structured like a mini-website or e-book: it is broken into linked pages you can navigate between using menus and cross-references. (This hyperlinked design actually predates the World Wide Web!) You can read Info documentation directly from the command line, through a GUI browser, in print, or online.

The Info interface can feel dated compared to modern web browsers, and uses different shortcuts than man. It is often the most complete source of documentation available for GNU utilities.

- Examples command
```
info ls
```
### How an Info Page is Structured
Each page in Info is called a node. Nodes act as the chapters and sections of a manual, arranged in a tree structure: a top-level node branches into chapters, which branch into sub-sections.

To jump between nodes, you use links called items:

## --help option


