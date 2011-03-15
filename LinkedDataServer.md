LinkedDataServer is a RESTful web service to publish a Sesame data store as Linked Data.  Given any [Sail](http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/Sail.html) containing RDF data which you would like to make available, LinkedDataServer will publish it on the Web in accordance with [Linked Data](http://www4.wiwiss.fu-berlin.de/bizer/pub/LinkedDataTutorial/) principles.

As the resources your data describes are often in a URI space other than your own domain, LinkedDataServer maps URIs on the fly; you only need to give it the base URI of your internal resources and the base URI of the resources as you would like them to appear in the Linked Data.

Here is a usage example:

    Sail = new MemoryStore();
    sail.initialize();

    [now add some data to the Sail]

    LinkedDataServer server = new LinkedDataServer(
        sail,
        "http://example.org",
        "http://localhost:8182",
        8182);

    server.getRouter().attach("/person", WebResource.class);
    server.getRouter().attach("/graph", GraphResource.class);
    server.start();

Now if you issue a GET request for an externally-visible URI:

    wget --header="Accept: application/rdf+xml" http://localhost:8182/person/arthur

you should receive an RDF description of the resource `http://example.org/person/arthur` after appropriate redirection and content negotiation.
