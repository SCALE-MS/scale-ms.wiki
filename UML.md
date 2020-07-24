The repository and wiki make occasional use of 
[UML diagrams](https://en.wikipedia.org/wiki/Unified_Modeling_Language#Diagrams)
encoded with [PlantUML](http://www.plantuml.com) syntax.
PlantUML input may be stored in `.puml` text files, embedded in RST with Sphinx directives, or encoded in URLs.

## Why PlantUML?

The text-based input is light-weight, human readable, and easily maintained in a revision control system, such as git.

The renderer supports both raster and vector formats. (`png` is default, but `svg` is well supported.)

The PlantUML project web site helpfully provides a free image server.
It is easy to convert PlantUML syntax into a URL-encoded string for remote rendering
either with a local tool or through the 
[demo server](http://www.plantuml.com/plantuml/uml/SyfFKj2rKt3CoKnELR1Io4ZDoSa70000) web interface.
The diagram can then be easily modified through the web interface for debugging or refinement.
The final syntax, image, or URL-encoded recipe can be copied for later use.

Sphinx extensions allow PlantUML inputs to be referenced from or embedded in RST files for built project documentation.

## Wiki usage

In the GitHub Wiki, PlantUML diagrams can be retrieved from the image server (rather than pre-rendered to image files) in two useful ways.
* A diagram file can be referenced by proxy through a plantuml.com image tag.
  Markdown syntax looks like `![img alt text](http://www.plantuml.com/plantuml/proxy?src=https://raw.github.com/plantuml/plantuml-server/master/src/main/webapp/resource/test2diagrams.txt&fmt=svg)`
* A diagram can be URL-encoded directly. Markdown syntax looks like
  `![img alt text](http://www.plantuml.com/plantuml/svg/SyfFKj2rKt3CoKnELR1Io4ZDoSa70000)`
  and is easily converted to editable text through the [demo server](http://www.plantuml.com/plantuml/uml/SyfFKj2rKt3CoKnELR1Io4ZDoSa70000) web interface.

The latter option is particularly useful during active discussions and for collaboratively maintaining the Wiki.
