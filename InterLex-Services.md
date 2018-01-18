# InterLex Services
Production services are available at scicrunch.org.  You can test services (especially if you are writing data) at beta.scicrunch.org

*Note: All endpoints below reference the Beta server

## Community Preferences
Services are available to retrieve information on community preferences

### Retrieve Community Preferred Terms
In order to filter for ReproNim specific terms you need to first retrieve the Community annotated terms
* **Community Short Name**: The short name (abbreviation) for the community (e.g. crnc)
* **API Key**: Your API key from your SciCrunch user dashboard

~~~~
curl -sv 'https://beta.scicrunch.org/api/1/ilx/community/terms/[Community Short Name]?key=[API Key]'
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