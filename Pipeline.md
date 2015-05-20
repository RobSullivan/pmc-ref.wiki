Setting up the pipeline for collecting and processing article data, references and citations from PubMed is quite a manual and fiddly process and is ripe for extracting to a [Node.js module](https://docs.npmjs.com/getting-started/creating-node-modules). Issue [#8](https://github.com/RobSullivan/pmc-ref/issues/8) has been opened.

The pipeline is comprised of various functions that coordinate three classes. A [CitationController](https://github.com/RobSullivan/pmc-ref/blob/master/controllers/CitationController.js), a [DocumentController](https://github.com/RobSullivan/pmc-ref/blob/master/controllers/DocumentController.js) and a [ReferencesController](https://github.com/RobSullivan/pmc-ref/blob/master/controllers/ReferencesController.js). Each class manages requests to PubMed and inserting documents to MongoDB.

###Starting from scratch, how is the data collected?

Starting with one article in the database


###How is the data processed?

TODO
