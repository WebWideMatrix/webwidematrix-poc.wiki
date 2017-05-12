
## Motivation
* The POC project demonstrates the Web-Wide-Matrix Access & Processing models, thru which a content feed can be converted into an Organized Space

* An important task in this conversion is to organize content by topics & concepts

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

## High-level Design
* Add an action that writes a clean article text to a common storage - local file system or S3
    * It should apply to buildings in floor 1
    * The purpose is to allow the reading of this article by actions that process all buildings in a floor

* Just like with buildings, use smell to attract resident hackers to process floors
    * Whenever a building is added to floor 1, the smell of the floor should increase
    * Whenever the smell of the floor is above some threshold, resident will be drawn to apply an action on the floor
    * Because the smell will be stronger than any building within the floor

* Have 2 actions that apply to Floor 1:

    * *Extract characterizing concepts*
        * This action will start an Apache Spark session to run the TF-IDF algorithm on all articles in the floor

        * The articles will be read from the common storage & the MLib TF-IDF algorithm will be applied

        * The Apache Spark session will result in a file, stored in the common storage, listing the most characterizing concepts per each document (the words with the highest TF-IDF score per each document)

        * The action will read the output file from the common storage & update the buildings corresponding to the article with the list of characterizing concepts

        * The smell of the floor will be reset once the action has completed

    * *Model topics & classify article*
        * This action will start an Apache Spark session to run the LDA algorithm on all articles in the floor

        * The articles will be read from the common storage & the MLib LDA algorithm will be applied

        * The Apache Spark session will result in a file, stored in the common storage, listing the set of topics (each defined by a list of words) representing the inferred topics, & the classification of each article to the most likely topics

        * The action will read the output file from the common storage, & create new buildings for the topics in the L2 floor. It will also add to the each topic building the list of articles classified to it

        * The smell of the floor will be reset once the action has completed