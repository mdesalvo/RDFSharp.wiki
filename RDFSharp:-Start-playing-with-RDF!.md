RDFSharp is a lightweight C# framework designed to ease the creation of .NET applications based on the **RDF model**, representing a straightforward **didactic** solution for start playing with RDF and Semantic Web concepts.

With RDFSharp it is possible to realize .NET applications capable of modeling, storing and querying RDF data. 
___
RDFSharp has a modular API made up of four layers: 

+ *RDFSharp.Model*
    + Create and manage _RDF models_ (resources, literals, triples, graphs, namespaces, datatypes, ...);
    + Exchange them using standard _RDF formats_ (NTriples, TriX, Turtle, Xml); 

+ *RDFSharp.Store*
    + Create and manage _RDF stores_ based on SQL (Firebird, MySQL, PostgreSQL, SQLite, SQL Server);
    + Create and manage _RDF federations_ giving integrated query access to multiple stores;

+ *RDFSharp.Query*
    + Create and execute _SPARQL queries_ on graphs, stores and federations to fluently query RDF data; 

+ *RDFSharp.Semantics*
    + Create, manage and validate _OWL-DL ontologies_ (classes, properties, restrictions, facts, relations, ...);
    + TBD: Create and execute _OWL-DL reasoners_ and materialize inferred RDF knowledge;

___
RDFSharp is also available for download on [NuGet](http://www.nuget.org/packages?q=rdfsharp) and [Codeplex](http://rdfsharp.codeplex.com/)!
___