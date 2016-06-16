### Harvesting eresource records

Eresource records are something that we were asked to highlight and promote.  These are part of our catalog, but are not stored with traditional marc tags.

Our first attempt at including them will use the following workflow

1. Harvest the eresource records into XML files
1. Ingest the XML files into solr with the import-xsl.php as you do OAI
1. Decide which solr core to use: catalog/biblio solr OR into a separate solr core

Pros and cons of the different solr core use:
   
* **biblio** This would throw them in with the rest of the catalog entries where they could be filtered and refined with the rest of the catalog results.  Use of a collection field or some other facet could be used to filter to the eresources. Prioritizing them (setting the top results of this set above all other catalog results) might proved difficult.  Vufind 3.0 has some filtered search results we might be able to use for this, and it's possible a recommendation module could be tweaked to do this as well.

Updated: -the use of the biblio core for the eresource/database records, allowed us to use a tabbed search feature for it, including it as a Solr:filtered[] option.  This did not allow for it to be included in the combined search, so could not be stacked as desired in the column output.

* **separate core** We could create a special eresources core.  This would enable us to have this searched in the combined search and placed where we desire in the combined results page.  They would be separate from the catalog for better or worse, and we don't know how that would work yet as we would need to duplicate the catalog functionality for it.
