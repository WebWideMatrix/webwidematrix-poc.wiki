# Extracting concepts & topics from articles

## Motivation
* The Web-Wide-Matrix POC project demonstrates how a content feed can be converted into an Organized Space

* To do that, it needs to organize content by topics & concepts

    * For example, layout articles as products in a supermarket, with aisles for topics (Sport/Politics/Technology) & shelves for concepts (NBA/Trump/Python)

* To do that, we need to teach the Resident Hackers to analyze a large set of articles, extract from them a list of topics & concepts, and associate each article with its most relevant topics & concepts

## Background
* Training Course 1 is a reference training course that converts Twitter feeds into a supermarket like Organized Space

* It works with a data-pipe that streams Twitter posts from the user's home feeds into buildings in Floor 0 of the user's daily building

* A training course encodes the knowledge for Resident Hackers to process a content feed

* The knowledge format is currently very simple, & consists of a set of rules of the form:

    * When encountering a building of certain content-type
    * Extract information from its payload as Action Input
    * Invoke some Action, providing it the Action Input
    * Extract information from the Action Output
    * Store it in a new or existing building

* The rules currently implemented in Training Course 1 are:

    * Extract Article links from the buildings in Floor  0 (containing Twitter posts), Invoke the Fetch-Article action, & store the retrieved articles as new buildings in Floor 1

    * Extract the Article text from the buildings in Floor 1 (containing articles), invoke the Extract-Metadata action & store the metadata on the same buildings

    * Extract metadata from the buildings in Floor 1 (containing articles with metadata) & store them as new buildings in Floor 2

* You can view these current actions in the POC [source code](https://github.com/WebWideMatrix/webwidematrix-poc/tree/master/fcs_aux/fconveys/actions)

* The next things we need to add to Training Course 1 are rules for:

    * Extracting concepts from articles that best characterize its content (using the `TF-IDF` algorithm)
    * Extracting topics from the articles & associating articles with topics (using the `LDA` algorithm)

* These 2 rules add complexity to our framework because:

    * The input for the rules isn't a single building, but rather the full set of buildings in a floor

    * The actions require large scale processing (expansive in terms of processing, memory, network & storage)

## Brain storm
* Have actions that run on a floor instead of a single building

* Use Apache Spark to implement the actions

    * Locally for dev (single node)
        * Use mongodb spark connector to load documents
    * Amazon EMR for production
        * Use S3 connector

* You may need a separate action for sending the articles to a storage (e.g., S3) as input for the actions

* Use Apache Spark `mlib` for:

    * TF-IDF
    * LDA

* You can use Python in Apache Spark for initial POC, but later we'll need to switch to Scala