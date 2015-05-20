Setting up the pipeline for collecting and processing article data, references and citations from PubMed is quite a manual and fiddly process and is ripe for extracting to a [Node.js module](https://docs.npmjs.com/getting-started/creating-node-modules). Issue [#8](https://github.com/RobSullivan/pmc-ref/issues/8) has been opened.

The pipeline is comprised of various functions that coordinate three classes. The main functions are [batchInsert](https://github.com/RobSullivan/pmc-ref/blob/master/pipeline/batchInsert.js), [batchReferencesCollect](https://github.com/RobSullivan/pmc-ref/blob/master/pipeline/batchReferencesCollect.js) and [batchCitationsCollect](https://github.com/RobSullivan/pmc-ref/blob/master/pipeline/batchCitationCollect.js). These functions then call articleData, update_references and collect_citations respectively. The idea being the process of collecting data could be done in stages from the command line by simply typing `node batchInsert` or `node batchReferencesCollect`. These functions coordinate the classes [CitationController](https://github.com/RobSullivan/pmc-ref/blob/master/controllers/CitationController.js), [DocumentController](https://github.com/RobSullivan/pmc-ref/blob/master/controllers/DocumentController.js) and [ReferencesController](https://github.com/RobSullivan/pmc-ref/blob/master/controllers/ReferencesController.js). An instance of a class manages requests to PubMed and inserting documents to MongoDB via ArticleModel and/or JournalModel (see [Schemas](https://github.com/RobSullivan/pmc-ref/wiki/Schemas) page).

###How is the data collected?

This assumes there is one document in the database that at a bare minimum looks like this:

    {
        "_id" : ObjectId("54170353222a2s7c22935274"),
        "__v" : 0,
        "is_ref_of" : [ ],
        "pmid" : 20614589,
        "references" : [ ]
    }

From this starting point...TODO

###How is the data processed?

TODO

###What can go wrong?

Massive TODO
