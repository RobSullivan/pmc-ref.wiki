##ArticleModel schema##

	
	//uses default ObjectId field for _id field
	
	title: { type: String, index:true}, 
	doi: { type: String, index:true}, // "10.1038/nature11413" format 
	pmid: {type: Number, index: true},
	pmcid: String,
	author: String,
	license: String,
	references: [{ type: ObjectId, ref: "ArticleModel" }], 
	is_ref_of: [{ type: ObjectId, ref: "ArticleModel"}], 
	journal: {type: ObjectId, ref: "JournalModel"}, 
	volume: Number,
	date: Date,
	year: String,
	link: String, // "http://dx.doi.org/" + doi
	spage: String,
	free_access: Boolean,
	abstract: String,
	citation_count: Number,
	citation_count_at_two: Number,
	citation_group: String,// value is string value of a range 25..50 if citation count is between those two values.
	reference_count: Number,
	group: String, //value is base for articles whose reference and citation data I've collected
	sub_group: String // value is either test or train. Train is data is used to train algorithms. Test group is used to test algorithms




##JournalModel schema##



	//uses default ObjectId for _id
	title : {type: String, index: true},
	mapping: {type: String, index: true},
	free_access: Boolean,
	publisher: String,
	articles: [{type: ObjectId, ref: 'ArticleModel'}],
	issn : String


##Using mongoose##