# Domain Analysis
The process of analyzing related software systems in a domain to find their common and variable parts


# Overview
We must know about the tools we will be using along the way, so this page is created as a result of comprehensive research. Any team member can consult this page whenever they need, and add new information as they find missing parts.

# Concepts

## Wikidata
[Wikidata](https://www.wikidata.org/wiki/Wikidata:Introduction) is a free, collaborative, multilingual, secondary knowledge base, collecting structured data to provide support for [Wikipedia](https://en.wikipedia.org/wiki/Wikipedia), [Wikimedia Commons](https://en.wikipedia.org/wiki/Wikimedia_Commons), the other [wikis](https://en.wikipedia.org/wiki/Wiki) of the [Wikimedia movement](https://www.wikidata.org/wiki/Help:Wikimedia), and to anyone in the world.
The Wikidata repository consists mainly of [items](https://www.wikidata.org/wiki/Special:MyLanguage/Help:Items), each one having a [label](https://www.wikidata.org/wiki/Special:MyLanguage/Help:Label), a [description](https://www.wikidata.org/wiki/Special:MyLanguage/Help:Description) and any number of [aliases](https://www.wikidata.org/wiki/Special:MyLanguage/Help:Aliases). Items are uniquely identified by a Q followed by a number, such as [Cuisine (Q1778821)](https://www.wikidata.org/wiki/Q1778821).

- All the data can be copied and used without any requirement for permission.
- Data is entered and maintained by many Wikidata editors
- Data entered in any language is immediately available in all other languages, editing in any language is possible.
- Data is highly structured and organized, making it possible for computers and programs to "understand" it.
- We are mostly using [Reasonator](https://reasonator.toolforge.org/) to search for Wikidata items.

## Linked Data
Structured data which is interlinked with other data so it becomes more useful through semantic queries. It is not only for human users, the structure of the data can be read automatically by computers.
The main principles are:
- [Uniform Resource Identifiers](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) (URIs) should be used to name and identify individual things.
- [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) URIs should be used to allow these things to be looked up, interpreted, and subsequently "dereferenced".
- Useful information about what a name identifies should be provided through open standards such as [RDF](https://en.wikipedia.org/wiki/Resource_Description_Framework), [SPARQL](https://en.wikipedia.org/wiki/SPARQL), etc.
- When publishing data on the Web, other things should be referred to using their HTTP URI-based names.

## Uniform Resource Identifiers
A unique sequence of characters that identifies an abstract or physical resource, such as resources on a webpage, mail address, phone number, books, real-world objects such as people and places, or concepts.
Examples:
- [International Standard Book Number](https://en.wikipedia.org/wiki/International_Standard_Book_Number) (ISBN) system, ISBN 0-486-27557-4 identifies a specific edition of Shakespeare's play [Romeo and Juliet](https://en.wikipedia.org/wiki/Romeo_and_Juliet).
- [Uniform Resource Locator](https://en.wikipedia.org/wiki/Uniform_Resource_Locator) (URL),  the URL http://example.org/wiki/Main_Page 


## SPARQL Semantic Queries
An RDF query language, that is, a semantic query language for databases. Wikidata provides an SPARQL endpoint including a powerful Web-GUI. With SPARQL you can extract any kind of data, with a query composed of logical combinations of triples.
SPARQL query service GUI is [here](https://query.wikidata.org/)


# Sources
- [Wikidata](https://www.wikidata.org/wiki/Wikidata:Introduction)
- [Linked Data](https://en.wikipedia.org/wiki/Linked_data)
- [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier)
- [SPARQL](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service)
- [So You Think You Know Git](https://www.youtube.com/watch?v=aolI_Rz0ZqY) - an excellent talk by a cocreator of GitHub
