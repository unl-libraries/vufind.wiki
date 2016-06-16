## Difficulties and questions we ran across during this implementation

### Marc mapping
Since the initial setup involved only programmers, mapping marc data for non-catalogers unfamiliar with where all the pertinent data is stored caused a few hiccups.

* Formats of the items especially was problematic producing hundreds of 'Unknown' format records.  Apparently much of the format information is stored in a bcode field in Sierra which is not an exportable marc field traditionally.  We are researching various methods to export marc records, including scripts to query the postgresql database, and/or use the Sierra API.

* Uniform titles and cross references.  Some issues were merely understanding what a cross reference and uniform title was.  We thought having the fields indexed was enough, and missed that we needed authority records, which we are currently working to ingest.

### Search strategies
How to present combined searches to the user and maintain a consistent experience.  Since we are including a variety of external sources, each with their own api/search query standards, it is proving difficult to determine how best to search across them all.  Phrase searching, proximity searching, exact matches - they all seem to behave slightly different depending on the source.  

### Result sorting/ranking
How to best rank and present search results.  Scoring in solr must be understood, and how additional external sources handle their results.  The EDS uses a combination of local settings and settings only changeable from the EBSCO admin (this includes things like limiting the databases).

### Non-marc records from the catalog and other sources
We encountered a lot of questions with trying to include records from our catalog that are non-marc (such as eresource records), and a few external OAI items as well.
Questions that came up:
1. mapping fields to the vufind fields.  This turned out to be a question regardless of marc or non-marc to be sure we indexed everything as was desired.  Titles were usually thought to be straightforward, until we found out about uniform titles, and alternate titles.  Fields used as facets, such as 'Institution', and 'collection' held different meanings for people, and needed to be clarified as to their use, both now and future.  Which fields to display and which to index came up as well.
2. whether to use the biblio core or another core to index the records, or another module/api method.  The pros and cons of combining a lot of stuff into the biblio core, makes it easy to use the default builtin SolrMarc functionality.  This meant we could not split the search out in combined search (only tabbed in version 3.0).  Creating a separate core means finding a way to use the same SolrMarc functionality with a secondary core, which we don't know how to do yet.