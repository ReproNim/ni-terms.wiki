# InterLex Services

_****Retrieve Community Preferred Terms****_
:  In order to filter for ReproNim specific terms you need to first retrieve the Community annotated terms
* **Community Short Name**: The short name (abbreviation) for the community
* **API Key**: Your API key from your SciCrunch user dashboard

~~~~
curl -sv 'https://scicrunch.org/api/1/ilx/community/terms/[Community Short Name]?key=[API Key]'
~~~~