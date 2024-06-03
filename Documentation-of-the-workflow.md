# Introduction

This Wiki is a documentation of a workflow that was pursued within the [NFDI4Ing Seed Fund (2022): RDM-Workflows for construction engineering and architecture](https://zenodo.org/records/7802981). The Project aimed to develop exemplary Application Profiles based on [Shapes Constraint Language (SHACL)](https://www.w3.org/TR/shacl/) for research data sets on buildings, created within the "Cluster of Excellence on Integrative Computational Design and Construction for Architecture" at the University of Stuttgart. The Application Profiles are meant to be utilized within the so called "Workbench", an RDF-based research data infrastructure developed within the DFG-funded Project Fachinformationsdienst (FID) BAUdigital at the University and State Library Darmstadt.

# Indexing of existing terminologies

In order to label research data with interoperable metadata and to make it available as interoperable data itself, it makes sense to use already defined terms from specialised vocabularies and ontologies. In the course of the project, a list of corresponding vocabularies and ontologies was compiled from various sources; both the sources and the identified vocabularies and ontologies are listed below.

## Sources to search for terminologies

- [NFDI4Ing Terminology Service](https://terminology.nfdi4ing.de/ts/) (broad)
- [NFDI4Culture Antelope](https://service.tib.eu/annotation/) (broad)
- [Linked Building Data Community Group](https://w3c-lbd-cg.github.io/lbd/UseCasesAndRequirements/)
- [Building Smart Data Dictionary (BSDD)](https://search.bsdd.buildingsmart.org)

## List of identified terminologies

| Name                                 | URL                                                                                 | Type         |
|--------------------------------------|-------------------------------------------------------------------------------------|--------------|
| FINDEX Bau                           | [https://service.tib.eu/ts4tib/ontologies/bau](https://service.tib.eu/ts4tib/ontologies/bau) | architectural|
| Getty                                | [https://www.getty.edu/research/tools/vocabularies/aat/](https://www.getty.edu/research/tools/vocabularies/aat/) | architectural|
| FID BAUdigital Subject Headings      | [https://terminology.tib.eu/ts/ontologies/bdsubj](https://terminology.tib.eu/ts/ontologies/bdsubj) | architectural|
| Building Topology Ontology           | [https://w3c-lbd-cg.github.io/bot/](https://w3c-lbd-cg.github.io/bot/) | architectural|
| ifcOWL                               | [https://standards.buildingsmart.org/IFC/DEV/IFC4/ADD2_TC1/OWL/index.html](https://standards.buildingsmart.org/IFC/DEV/IFC4/ADD2_TC1/OWL/index.html) | architectural|
| Digital Construction Lifecycle (dicl)| [https://terminology.tib.eu/ts/ontologies/dicl](https://terminology.tib.eu/ts/ontologies/dicl) | architectural|
| Uniclass2                            | [http://www.cpic.org.uk/uniclass2/](http://www.cpic.org.uk/uniclass2/) | architectural|
| Building Ontology                    | [https://bimerr.iot.linkeddata.es/def/building/#Storey](https://bimerr.iot.linkeddata.es/def/building/#Storey) | architectural|
| Real Estate Core                     | [https://dev.realestatecore.io/ontology/](https://dev.realestatecore.io/ontology/) | architectural|
| Building Element Ontology            | [https://pi.pauwel.be/voc/buildingelement/index-en.html](https://pi.pauwel.be/voc/buildingelement/index-en.html) | architectural|
| cidoc CRM                            | [https://www.cidoc-crm.org](https://www.cidoc-crm.org) | broad        |
| dbpedia                              | [https://www.dbpedia.org/about/](https://www.dbpedia.org/about/) | broad        |
| Information Objects Ontology         | [https://bimerr.iot.linkeddata.es/def/information-objects/](https://bimerr.iot.linkeddata.es/def/information-objects/) | broad        |
| Quantities, Units, Dimensions and Types (QUDT) Schema | [https://www.qudt.org/doc/DOC_SCHEMA-QUDT.html](https://www.qudt.org/doc/DOC_SCHEMA-QUDT.html) | broad        |
| Geometry Ontology                    | [https://terminology.tib.eu/ts/ontologies/icitygeom](https://terminology.tib.eu/ts/ontologies/icitygeom) | broad        |
| Friend of a Friend                   | [http://xmlns.com/foaf/spec/](http://xmlns.com/foaf/spec/) | generic      |
| The Organization Ontology            | [https://www.w3.org/TR/vocab-org/](https://www.w3.org/TR/vocab-org/) | generic      |
| Datacite                             | [https://schema.datacite.org/meta/kernel-4.4/](https://schema.datacite.org/meta/kernel-4.4/) | generic      |
| Dublin Core                          | [https://www.dublincore.org/specifications/dublin-core/dcmi-terms/](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/) | generic      |
| DCAT                                 | [https://www.dcat-ap.de/def/dcatde/2.0/spec/](https://www.dcat-ap.de/def/dcatde/2.0/spec/) | generic      |
| Metadata4Ing                         | [https://nfdi4ing.pages.rwth-aachen.de/metadata4ing/metadata4ing/](https://nfdi4ing.pages.rwth-aachen.de/metadata4ing/metadata4ing/) | generic      |


# Creating Application Profiles

The [NFDI4Ing Metadata Profile Service](https://profiles.nfdi4ing.de/) was used in this project to create Application Profiles. This service is a no-code application for creating application profiles as [SHACL](https://www.w3.org/TR/shacl/) Shapes, in which terms can be found via a search bar or linked to IRIs of terms via individual entries and corresponding constraints (e.g. `data type: number`, `max: 200`) can be defined via dropdowns and input fields. The service also offers the option of displaying the generated application profiles as a graph and as an input form as well as publishing the application profiles.

Example from this project:
`@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix org: <http://www.w3.org/ns/org#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix schema: <http://schema.org/> .
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix aps: <https://w3id.org/nfdi4ing/profiles/> .
@prefix example: <http://example.org/> .
@prefix geo:     <http://www.opengis.net/ont/geosparql#> .


<https://w3id.org/nfdi4ing/profiles/4888d2cf-04b4-43b5-bb7d-2cad7c7754b8/> 
    dcterms:created "2023-09-29"^^xsd:date ;
	dcterms:creator "Roger Winkler" ;
	dcterms:description "Core Building Profile"@en ;
	dcterms:license "https://spdx.org/licenses/CC-BY-4.0.html" ;
	dcterms:title "Building" ;
	a rdfs:Class, sh:NodeShape ;
	owl:imports <https://w3id.org/nfdi4ing/profiles/385dbd12-c082-4635-bec2-4e92e5b2f741/> ;
	sh:closed false ;
	sh:property [
		sh:datatype xsd:int ;
		sh:name "ProjectID"@de, "ProjectID"@en ;
		sh:order 1 ;
		sh:path	org:identifier;
	], [
		sh:datatype xsd:string ;
		sh:name "ProjectName"@de, "ProjectName"@en ;
		sh:order 2 ;
		sh:path foaf:name ;
	], [
		sh:datatype xsd:int ;
		sh:name "YearBuilt"@de, "YearBuilt"@en ;
		sh:order 3 ;
		sh:path schema:yearBuilt ;
	], [
        sh:datatype     geo:wktLiteral ;
        sh:description  "Format WKT, e.g. POINT(8.65 49.87)" ;
        sh:name         "Coordinates"@en ;
        sh:path         geo:asWKT ;
        sh:order         4 ;
        sh:pattern      "^POINT\\([+\\-]?(?:[0-9]*[.])?[0-9]+ [+\\-]?(?:[0-9]*[.])?[0-9]+\\)|POLYGON\\(\\((?:[+\\-]?(?:[0-9]*[.])?[0-9]+[ ,]?){3,}\\)\\)$"
	], [
		sh:name "has Stakeholder"@de, "has Stakeholder"@en ;
		sh:order 5 ;
		sh:minCount 1 ;
		sh:path <https://w3id.org/i40/sto#hasStakeholder> ;
		sh:node <https://w3id.org/nfdi4ing/profiles/385dbd12-c082-4635-bec2-4e92e5b2f741/> ;
	] .

<https://w3id.org/nfdi4ing/profiles/385dbd12-c082-4635-bec2-4e92e5b2f741/> 
    dcterms:created "2023-09-29"^^xsd:date ;
	dcterms:creator "Roger Winkler" ;
	dcterms:description "Stakeholder involved in the planning or construction of a building"@en ;
	dcterms:license "https://spdx.org/licenses/CC-BY-4.0.html" ;
	dcterms:title "Stakeholder"@en ;
	a rdfs:Class, sh:NodeShape ;
	sh:closed false ;
	sh:property [
		sh:datatype xsd:int ;
		sh:name "StakeholderID"@de, "StakeholderID"@en ;
		sh:order 1 ;
		sh:path org:identifier ;
	], [
		sh:datatype xsd:string ;
		sh:name "StakeholderName"@de, "StakeholderName"@en ;
		sh:order 2 ;
		sh:path foaf:name ;
	], [
		sh:class example:role ;
		sh:name "StakeholderProfession"@de, "StakeholderProfession"@en ;
		sh:order 3 ;
		sh:path <http://www.w3id.org/ecsel-dr-ORG#has_role>;
	] .


example:Architect rdf:type example:role ;
  rdfs:label "Architect" .

example:Engineer rdf:type example:role ;
  rdfs:label "Engineer" .`

# Creating a Datagraph

## How to prepare your data for the tool

The [CSV-RDF-Mapper README](https://github.com/winroger/csv-rdf-mapper) provides all needed information on the capabilities of the tool. Once an Application Profile is prepared, it is recommended to use similar naming for the csv-column-headers as the `sh:name` properties in the SHACL-shapes, as those will be automatically matched and do not have to be assigned manually on the web-interface.

## How to use the CSV-RDF-Mapper

1. Upload the SHACL-based Application Profile (turtle)
2. Upload the tabular data (csv)
3. Match the `Nodeshapes` with the csv-files
4. Match the `Properties` for each `NodeShape` with matched Table's column header
5. Click the "Create Datagraph" button and copy it for further usage

## Further usage of the CSV-RDF-Mapper

- The created RDF-Graph can be processed and analyzed f.e. with Jupyter Notebooks via Python or searched f.e. with the [SPARQL-Playground](https://atomgraph.github.io/SPARQL-Playground/) to create a new RDF- or Table-based output.
