# InterLex Services
Production services are available at scicrunch.org.  You can test services (especially if you are writing data) at beta.scicrunch.org

*Note: All endpoints below reference the Beta server

## Community Preferences
Services are available to retrieve information on community preferences

### Retrieve Community Preferred Terms
In order to filter for ReproNim specific terms you need to first retrieve the Community annotated terms
* **Community Short Name**: The short name (abbreviation) for the community (e.g. crnc)
* **API Key**: Your API key from your SciCrunch user dashboard

#### Request
~~~~
curl -sv 'https://beta.scicrunch.org/api/1/ilx/community/terms/[Community Short Name]?key=[API Key]'
~~~~

#### Request Example
~~~~
curl -sv 'https://beta.scicrunch.org/api/1/ilx/community/terms/scicrunch?key=[API Key]'
~~~~

#### Returned Value
~~~~
{"data":["tmp_0107497","tmp_0107423","tmp_0101839","tmp_0100612","tmp_0105405","tmp_0102514"],"success":true}
~~~~

## Elastic Search Term Search
Pass through service to access full ElasticSearch query API.  Full reference available at [https://www.elastic.co/guide/en/elasticsearch/reference/5.1/query-dsl.html](https://www.elastic.co/guide/en/elasticsearch/reference/5.1/query-dsl.html)

### Example of a boolean query
This query uses information from the community preference service above to return a set of preferred terms (i.e. ilx_0115066) and searches for cde's that refer to age.
* **API Key**: Your API key from your SciCrunch user dashboard
~~~~
curl -XGET 'https://beta.scicrunch.org/api/1/elastic-ilx/scicrunch/term/_search?key=[API Key]' -H 'Content-Type: application/json' -d'
{
  "query": {
    "bool": {
       "must" : [
       {  "term" : { "type" : "cde" } },
       { "term" : { "ancestors.ilx" : "ilx_0115066" } },
       { "multi_match" : {
         "query":    "age", 
         "fields": [ "label", "definition" ] 
       } }
	]
    }
  }
}
‘
~~~~

## Term Utilization Mappings
Services are available to denote where terms are used (e.g. in databases, datasets, etc...)

### Submit term - source mapping
* **source**: The source where a term has been matched to or used in
* **value**: Full value of the matched entity
* **martched_value**: Term variant that matched
* **is_ambiguous**: Are there multiple potential matches [true, false]
* **is_whole**: Did the term match the full entity value [true, false]
* **source_level_1**: First level of source where match occurred 
* **source_level_2**: Second level of source where match occurred 
* **concept_id**: The CURIE ID of the matched term
* **API Key**: Your API key from your SciCrunch user dashboard

~~~~
curl -sv -H 'Content-type: application/json' -X POST 'https://beta.scicrunch.org/api/1/term/mappings?key=[API Key]' --data '
{
    "source": “NIDM",
    "value": "test value 1",
    "matched_value": "value 1",
    "is_ambiguous": "false",
    "is_whole": "false",
    "source_level_1": "Source Part",
    "source_level_2": "Source Subpart",
    "concept_id": "CHEBI:48282"
}
'
~~~~


### Retrieve mappings by CURIE
* **CURIE**: CURIE to search for (e.g. CHEBI:48282)
* **API Key**: Your API key from your SciCrunch user dashboard

~~~~
# search by curie
curl -sv 'https://beta.scicrunch.org/api/1/ilx/mappings/curie/[CURIE]?key=[API Key]'
~~~~

### Retrieve mappings by matched value
* **Matched Value**: Value to search for (e.g. cerebellum)
* **API Key**: Your API key from your SciCrunch user dashboard

~~~~
curl -sv 'https://beta.scicrunch.org/api/1/ilx/mappings/value/[Matched Value]?key=[API Key]'
~~~~