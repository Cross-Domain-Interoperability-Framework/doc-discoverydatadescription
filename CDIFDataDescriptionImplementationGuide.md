---
title: CDIF Data Description Document specification
date: 2026-04-24
---

# Introduction

This document includes all of the classes and properties to document a resource with properties from cdif Core, cdif Discovery, and cdif Data Description. The Data Description profile extends the Discovery profile with detailed variable documentation. It composes: 1) the cdifCore base properties (mandatory and optional); 2) discovery-oriented properties (measurement technique, spatial/temporal coverage, quality); and 3) data description extensions that add requirements for variable identifiers, physical data types, and distribution-level file characterisation. Conformance to this profile entails populating all mandatory content from cdifCore, using recommended discovery properties, and providing the additional data description constraints. The implementation target is an rdf serialisation, which is an open world logical model; users are thus free to add additional properties that they find useful for dataset documentation in their community, but these can be ignored by other users without penalty.

The JSON syntax is defined by the [ECMA JSON specification](https://www.ecma-international.org/publications-and-standards/standards/ecma-404/), and JSON-LD is specified in the [JSON-LD 1.1 recommendation](https://www.w3.org/TR/json-ld11/) from the World Wide Web Consortium (W3C). This serialisation is designed for linked data applications that will translate the JSON into a set of {subject, predicate, object} triples that can be loaded into an RDF database for processing. The JSON-LD context binds JSON keys to URIs for more precise semantics, and the use of URIs to identify entities and property values in the metadata will maximise the linkage with resources on the wider web to build an ever-expanding global knowledge graph.

# Table of contents

- [Model](#model)
- [Classes](#classes)
  - [Action](#action)
  - [Base Class DataSet](#base-class-dataset)
  - [cdi:CategoryStatistics](#cdicategorystatistics)
  - [cdi:Statistics](#cdistatistics)
  - [cdif:EnumerationDomain](#cdifenumerationdomain)
  - [cdif:PrimaryKey](#cdifprimarykey)
  - [cdif:SentinelValueDomain](#cdifsentinelvaluedomain)
  - [cdi:StatisticsCollection](#cdistatisticscollection)
  - [cdif:SubstantiveValueDomain](#cdifsubstantivevaluedomain)
  - [cdi:InstanceVariable](#cdiinstancevariable)
  - [CdifPhysicalMapping](#cdifphysicalmapping)
  - [ContactPoint](#contactpoint)
  - [Contributor](#contributor)
  - [Data Download](#data-download)
  - [DataCatalog](#datacatalog)
  - [Dataset/dcat:CatalogRecord](#datasetdcatcatalogrecord)
  - [Defined Term](#defined-term)
  - [dqv:QualityMeasurement](#dqvqualitymeasurement)
  - [EntryPoint](#entrypoint)
  - [GeoCoordinates](#geocoordinates)
  - [GeoShape](#geoshape)
  - [Labeled Link](#labeled-link)
  - [LinkRole](#linkrole)
  - [MonetaryGrant](#monetarygrant)
  - [Organization](#organization)
  - [Person](#person)
  - [Place](#place)
  - [PropertyValue-(identifier)](#propertyvalue-identifier)
  - [PropertyValue-(variableMeasured)](#propertyvalue-variablemeasured)
  - [PropertyValueSpecification](#propertyvaluespecification)
  - [sf:SimpleFeature](#sfsimplefeature)
  - [spdx:Checksum](#spdxchecksum-1)
  - [time:Instant](#timeinstant)
  - [time:Proper Interval](#timeproper-interval)
  - [time:TimePosition](#timetimeposition)
  - [Web API](#web-api)
- [Value types](#value-types)
  - [Object reference](#object-reference)
  - [cdifConceptOrTerm](#cdifconceptorterm)
  - [cdifConceptOrTermOrString](#cdifconceptortermorstring)
  - [xsdDataType](#xsddatatype)
- [Namespaces](#namespaces)
- [Notes on schema.org implementation](#notes-on-schemaorg-implementation)
  - [JSON-LD \@type](#json-ld-type)
  - [URI-shape values in `propertyID` and `additionalType`](#uri-shape-values-in-propertyid-and-additionaltype)
  - [Repeating values](#repeating-values)
  - [Namespace prefixes and JSON validation.](#namespace-prefixes-and-json-validation)
  - [Use of dcat:CatalogRecord](#use-of-dcatcatalogrecord)
  - [Polymorphism of PropertyValue](#polymorphism-of-propertyvalue)

# Model

[^ Back to TOC](#table-of-contents)

All classes and properties are implemented with schema.org types and attributes unless there is a prefix indicating use of elements from other vocabularies. See the context section for prefixes used and their mapping to URIs.

# Classes

<a id="classes-added-by-cdif-data-description-profile"></a>
<a id="classes-added-by-cdif-discovery-profile"></a>
<a id="other-classes-used-for-cdif-core"></a>

[^ Back to TOC](#table-of-contents)

The classes this document specification uses, in alphabetical order. The root `schema:Dataset` (Base Class DataSet) is the described resource; the others are the values of its properties, or of each other's.

|class|`@type` token|role|
|-|-|-|
|[Action](#action)|`schema:Action` or a subtype|An operation offered by a Web API; an item of its `potentialAction`.|
|[Base Class DataSet](#base-class-dataset)|`schema:Dataset`|The described resource; the document root.|
|[cdi:CategoryStatistics](#cdicategorystatistics)|`cdi:CategoryStatistics`|Statistics for one Category of an instance variable.|
|[cdi:Statistics](#cdistatistics)|`cdi:Statistics`|A bundle of Statistic value objects for an instance variable.|
|[cdif:EnumerationDomain](#cdifenumerationdomain)|`cdif:EnumerationDomain`|A codelist documented as an enumerated value domain; the value of `cdif:takesValuesFrom`.|
|[cdif:PrimaryKey](#cdifprimarykey)|`cdif:PrimaryKey`|The primary key of the dataset; the value of `cdif:hasPrimaryKey`.|
|[cdif:SentinelValueDomain](#cdifsentinelvaluedomain)|`cdif:SentinelValueDomain`|The sentinel (missing, not-applicable) codes of a variable; the value of `cdif:takesSentinelValuesFrom`.|
|[cdi:StatisticsCollection](#cdistatisticscollection)|`cdi:StatisticsCollection`|A group of `cdi:Statistics` nodes; the value of `cdif:isDescribedByStatisticsCollection`, or an item of `cdif:statistics`.|
|[cdif:SubstantiveValueDomain](#cdifsubstantivevaluedomain)|`cdif:SubstantiveValueDomain`|The valid, meaningful values of a variable; the value of `cdif:takesSubstantiveValuesFrom`.|
|[cdi:InstanceVariable](#cdiinstancevariable)|`cdi:InstanceVariable` (with `schema:PropertyValue` or `schema:PropertyValueSpecification`)|A variable the dataset measures; the item type of `schema:variableMeasured`.|
|[CdifPhysicalMapping](#cdifphysicalmapping)|`cdif:PhysicalMapping`, `cdif:TextMapping` or `cdif:LocatorMapping`|How one variable is realised in a distribution; an item of `cdif:hasPhysicalMapping`.|
|[ContactPoint](#contactpoint)|`schema:ContactPoint`|How to contact a person; the value of a Person's `contactPoint`.|
|[Contributor](#contributor)|`schema:Role`|A contributor with an assigned role; an item of `contributor`.|
|[Data Download](#data-download)|`schema:DataDownload`|File-based access to the resource; a value of `distribution`.|
|[cdi:TabularTextDataSet](#cditabulartextdataset)|`cdi:TabularTextDataSet` (on a `schema:DataDownload`)|A distribution that is a delimited or fixed-width text file.|
|[cdi:StructuredDataSet](#cdistructureddataset)|`cdi:StructuredDataSet` (on a `schema:DataDownload`)|A distribution that is a structured (hierarchical) document such as XML or JSON.|
|[DataCatalog](#datacatalog)|`schema:DataCatalog`|The catalogue the metadata record comes from; the value of `includedInDataCatalog`.|
|[Dataset/dcat:CatalogRecord](#datasetdcatcatalogrecord)|`schema:Dataset` (additionalType `dcat:CatalogRecord`)|The metadata record itself, as distinct from the resource it describes; the value of `subjectOf`.|
|[Defined Term](#defined-term)|`schema:DefinedTerm`|A term from a controlled vocabulary.|
|[dqv:QualityMeasurement](#dqvqualitymeasurement)|`dqv:QualityMeasurement`|A quality measurement reported for the resource; an item of `dqv:hasQualityMeasurement`.|
|[EntryPoint](#entrypoint)|`schema:EntryPoint`|The target URL of an Action or of a LinkRole.|
|[GeoCoordinates](#geocoordinates)|`schema:GeoCoordinates`|A point location; a value of a Place's `geo`.|
|[GeoShape](#geoshape)|`schema:GeoShape`|A bounding box or a line; a value of a Place's `geo`.|
|[Labeled Link](#labeled-link)|`schema:CreativeWork`|A work at a URL, such as a licence or a policy document.|
|[LinkRole](#linkrole)|`schema:LinkRole`|A typed link to a related resource; an item of `relatedLink`.|
|[MonetaryGrant](#monetarygrant)|`schema:MonetaryGrant`|A source of funding for the described resource; an item of `funding`.|
|[Organization](#organization)|`schema:Organization`|An organisation acting as an agent.|
|[Person](#person)|`schema:Person`|A person acting as an agent.|
|[Place](#place)|`schema:Place`|A named or geolocated place; an item of `spatialCoverage`.|
|[PropertyValue-(identifier)](#propertyvalue-identifier)|`schema:PropertyValue`|A structured identifier; a value of `identifier`.|
|[PropertyValue-(variableMeasured)](#propertyvalue-variablemeasured)|`schema:PropertyValue` or `schema:PropertyValueSpecification`|The schema.org base properties of a `variableMeasured` item.|
|[PropertyValueSpecification](#propertyvaluespecification)|`schema:PropertyValueSpecification`|A parameter in an Action's URL template; an item of `query-input`.|
|[sf:SimpleFeature](#sfsimplefeature)|an `sf:` geometry type, e.g. `sf:Point`|A WKT geometry; the value of a Place's `geosparql:hasGeometry`.|
|[spdx:Checksum](#spdxchecksum-1)|`spdx:Checksum`|A checksum of a downloadable file; the value of `spdx:checksum`.|
|[time:Instant](#timeinstant)|`time:Instant`|A bound of a time interval.|
|[time:Proper Interval](#timeproper-interval)|`time:ProperInterval`|A time interval; an item of `temporalCoverage`.|
|[time:TimePosition](#timetimeposition)|`time:TimePosition`|A numeric position in a temporal reference system; the value of `time:inTimePosition`.|
|[Web API](#web-api)|`schema:WebAPI`|Access to the resource through a web service; a value of `distribution`.|

Structures that are not classes in their own right — object references, `cdifConceptOrTerm`, `cdifConceptOrTermOrString` and `xsdDataType` — are described under [Value types](#value-types).

## Action

[^ Back to TOC](#table-of-contents)

An operation offered by a Web API; an item of its `potentialAction`.

|property|cardinality|content|
|-|-|-|
|`schema:name`|**Required**|string|
|`schema:target`|**Required**|[EntryPoint](#entrypoint)|
|`@type`|**Required**, Repeatable|string.uri|
|`schema:result`|Optional|an action result object (the `actionResult` building block) -- typed `schema:DataDownload` but, unlike a file distribution, with **no** `schema:contentUrl` or `schema:contentSize` (the response is generated per request). It carries `schema:name`, `schema:description`, `schema:encodingFormat`, `dcterms:conformsTo`. It may optionally additionally be typed `cdi:PhysicalDataSet` (or a subclass `cdi:TabularTextDataSet` / `cdi:StructuredDataSet`).|
|`schema:object`|Optional|Thing|
|`query-input`|Optional, Repeatable|[PropertyValueSpecification](#propertyvaluespecification)|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri
* **Description:** The rdf type default is \'Action\', but any of these schema.org actions will validate: {Action, AssessAction, ConsumeAction, ControlAction, CreateAction, DeleteAction, FindAction, InteractAction, MoveAction, PlayAction, SearchAction, TransferAction, UpdateAction}

### schema:name

* **Cardinality:** Required
* **Content:** string
* **Description:** text label for the action

### schema:target

* **Cardinality:** Required
* **Content:** [EntryPoint](#entrypoint)
* **Description:** specifies the request target location and request syntax

### schema:result

* **Cardinality:** Optional
* **Content:** an action result object (the `actionResult` building block) -- typed `schema:DataDownload` but, unlike a file distribution, with **no** `schema:contentUrl` or `schema:contentSize` (the response is generated per request). It carries `schema:name`, `schema:description`, `schema:encodingFormat`, `dcterms:conformsTo`. It may optionally additionally be typed `cdi:PhysicalDataSet` (or a subclass `cdi:TabularTextDataSet` / `cdi:StructuredDataSet`).
* **Description:** specifies the serialisation scheme (encoding format, information model) for the expected representation of the API response. The result describes the *bytes* the service produces; the WebAPI distribution itself describes the *service*. At the Data Description level, when the result is additionally typed `cdi:PhysicalDataSet`, it may carry the physical-realisation properties.

- `cdif:characterSet` — character encoding of the response
- `cdif:hasPhysicalMapping` — see [CdifPhysicalMapping](#cdifphysicalmapping). The `cdif:formatsInstanceVariable` references inside each mapping point at `@id`s in the parent Dataset's `schema:variableMeasured` (the API response is another physical realisation of those same InstanceVariables; do not redeclare the variables on the result).

At the Data Structure level, the result also carries `cdif:isStructuredBy` (an inline `cdi:DataStructure` or `@id`-reference to one declared elsewhere). The Data Structure referenced from a WebAPI's `schema:result` MAY differ from the one referenced by sibling DataDownload distributions — e.g., the API may serve a long-format variant of a wide-format file download. `cdi:PhysicalDataSet` typing belongs on the result, NOT on the WebAPI distribution itself.

### schema:object

* **Cardinality:** Optional
* **Content:** Thing
* **Description:** Specifies the resource that is the object (input) of the action. The value is an open ended class (Thing can be anything...) for general description of Actions. When schema:Action (or a subclass) is used to describe operations for a WebAPI distribution (the normal CDIF usage), the object is implicitly the resource that is the subject of the containing metadata record, so this property would be superfluous.

### query-input

* **Cardinality:** Optional, Repeatable
* **Content:** [PropertyValueSpecification](#propertyvaluespecification)
* **Description:** set of explanations of the parameters in the URL template for the target EntryPoint.

## Base Class DataSet

[^ Back to TOC](#table-of-contents)

This profile applies to description of resources that can be described using the properties defined in the [CDIF discovery information model](https://cross-domain-interoperability-framework.github.io/cdifbook/metadata/contentmodel.html#basic-discovery-metadata-content-model) . For implementation using the schema.org vocabulary, these are typed as schema:Dataset.

|property|cardinality|content|
|-|-|-|
|`@id`|**Required**|string|
|`@type`|**Required**, Repeatable|string.uri|
|`schema:name`|**Required**|string|
|`schema:identifier`|**Required**|string.uri or [PropertyValue-(identifier)](#propertyvalue-identifier)|
|`schema:dateModified`|**Required**|string, ISO 8601 format|
|`schema:subjectOf`|**Required**|[Dataset/dcat:CatalogRecord](#datasetdcatcatalogrecord)|
|`schema:variableMeasured`|**Required**, Repeatable|[PropertyValue-(variableMeasured)](#propertyvalue-variablemeasured) or [PropertyValueSpecification](#propertyvaluespecification), extended as [cdi:InstanceVariable](#cdiinstancevariable)|
|`schema:conditionsOfAccess`|Required if no licence, Repeatable|string, [object reference](#object-reference), or [LabeledLink](#labeled-link)|
|`schema:license`|Required if no conditionsOfAccess, Repeatable|string, [object reference](#object-reference), or [LabeledLink](#labeled-link)|
|`schema:url`|Required if no distribution|string.uri|
|`schema:distribution`|Required if no url, Repeatable|[DataDownload](#data-download) or [WebAPI](#web-api)|
|`schema:description`|Optional|string|
|`schema:additionalType`|Optional, Repeatable|string, [object reference](#object-reference), [DefinedTerm](#defined-term) or skos:Concept (an inline concept needs an `@id`); URI-shaped values must be `{"@id": "..."}` (see [URI-shape values](#uri-shape-values-in-propertyid-and-additionaltype))|
|`schema:sameAs`|Optional, Repeatable|string, [object reference](#object-reference), or PropertyValue|
|`schema:version`|Optional|string or number|
|`schema:inLanguage`|Optional|string|
|`schema:datePublished`|Optional|string, [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601)|
|`schema:relatedLink`|Optional, Repeatable|[LinkRole](#linkrole)|
|`schema:publishingPrinciples`|Optional, Repeatable|string, [object reference](#object-reference), or [LabeledLink](#labeled-link)|
|`schema:keywords`|Optional, Repeatable|string, [object reference](#object-reference), [DefinedTerm](#defined-term) or skos:Concept|
|`schema:creator`|Optional, Repeatable|List of [object reference](#object-reference), [Person](#person), or [Organization](#organization)|
|`schema:contributor`|Optional, Repeatable|[object reference](#object-reference), [Person](#person), [Organization](#organization), or [Contributor](#contributor) (`schema:Role`)|
|`schema:publisher`|Optional|[object reference](#object-reference), [Person](#person), or [Organization](#organization)|
|`schema:provider`|Optional, Repeatable|[object reference](#object-reference), [Person](#person), or [Organization](#organization)|
|`schema:funding`|Optional, Repeatable|[MonetaryGrant](#monetarygrant)|
|`prov:wasGeneratedBy`|Optional, Repeatable|prov:Activity whose `prov:used` items are strings or [object reference](#object-reference)s|
|`prov:wasDerivedFrom`|Optional, Repeatable|string, [object reference](#object-reference), [LabeledLink](#labeled-link)|
|`schema:measurementTechnique`|Optional, Repeatable|string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept (inline, with skos:prefLabel, skos:definition and skos:inScheme)|
|`schema:spatialCoverage`|Optional, Repeatable|[Place](#place)|
|`schema:temporalCoverage`|Optional, Repeatable|string (ISO 8601) or [time:ProperInterval](#timeproper-interval)|
|`dqv:hasQualityMeasurement`|Optional, Repeatable|[dqv:QualityMeasurement](#dqvqualitymeasurement)|
|`cdif:hasPrimaryKey`|Optional|[cdif:PrimaryKey](#cdifprimarykey)|
|`cdif:statistics`|Optional, Repeatable|[cdi:Statistics](#cdistatistics), [cdi:CategoryStatistics](#cdicategorystatistics), or [cdi:StatisticsCollection](#cdistatisticscollection); inline or `@id`-reference|

**Required Properties from cdif Core profile** <a id="required-properties-from-cdif-core-profile"></a>

### @id

* **Cardinality:** Required
* **Content:** string
* **Description:** This is an identifier for this node in an rdf graph. JSON-LD key is \@id.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri
* **Description:** The type property specifies the rdf:type classification. For this implementation, the type is represented with the JSON-LD \@type property, and must include \'Dataset\'. JSON-LD key is \@type. Type assertions here should be understood to imply the usage of properties associated with the identified type, whether from schema.org or other vocabularies that might define the type.

### schema:name

* **Cardinality:** Required
* **Content:** string
* **Description:** A descriptive name of a dataset (e.g., \'Snow depth in Northern Hemisphere\'). The name should uniquely identify the described resource for human use, in the scope of the metadata catalogue containing this metadata record. Schema.org property, in namespace \'http://schema.org/\'.

### schema:identifier

* **Cardinality:** Required
* **Content:** string.uri or [PropertyValue-(identifier)](#propertyvalue-identifier)
* **Description:** The primary identifier for the described resource; other identifiers should be listed in the sameAs field. CDIF recommends that if the identifier is a resolvable URI, use the string option; if the identifier is a string that is not a resolvable URI, use the schema:PropertyValue class to provide context for interpreting the identifier. Schema.org property, in namespace \'http://schema.org/\'.

### schema:dateModified

* **Cardinality:** Required
* **Content:** string, ISO 8601 format
* **Description:** ISO8601 formatted date (and optional time if relevant) when Dataset was last updated

- **CHOICE at least one of two options:**

### schema:conditionsOfAccess

* **Cardinality:** Required if no licence, Repeatable
* **Content:** string, [object reference](#object-reference), or [LabeledLink](#labeled-link)
* **Description:** Text statement of conditions for use and access; if an online resource documents the restrictions or a URI is used to identify the conditions, recommend using the LabeledLink option, implemented as schema:CreativeWork, to provide a label (name) and an identifier (URI or URL).

### schema:license

* **Cardinality:** Required if no conditionsOfAccess, Repeatable
* **Content:** string, [object reference](#object-reference), or [LabeledLink](#labeled-link)
* **Description:** Legal statement of conditions for use and access; recommend using the [LabeledLink](#labeled-link) option, implemented by schema:CreativeWork to provide a label (name) for the licence, and an identifier. Sources of licence identifiers: https://opensource.org/licenses/, https://creativecommons.org/about/cclicenses/, https://spdx.org/licenses/, http://cor.esipfed.org/ont/earthcube/swl. If only a string is provided, it should be recognisable name for the licence. If resolvable URI is available, use the object reference.

- **CHOICE at least one of two options:**

### schema:url

* **Cardinality:** Required if no distribution
* **Content:** string.uri
* **Description:** Web Location of a page describing the resource (landing page), might provide links or instructions to get resource content; analogous to dcat:landingPage.

### schema:distribution

* **Cardinality:** Required if no url, Repeatable
* **Content:** [DataDownload](#data-download) or [WebAPI](#web-api)
* **Description:** specifies how to download the data in a specific format or access via a web API. This property describes where to get the data and in what format by using the schema:DataDownload type. If user must access data through a landing page, provide link to landing page in the \'url\' property for the dataset, not a distribution contentUrl. At the Data Description level, a DataDownload distribution gains cdif:characterSet and cdif:hasPhysicalMapping (per-field physical mappings); file size is recorded with the Core schema:contentSize property. A WebAPI distribution gains these on its potentialAction's schema:result rather than on the distribution itself.

### schema:subjectOf

* **Cardinality:** Required
* **Content:** [Dataset/dcat:CatalogRecord](#datasetdcatcatalogrecord)
* **Description:** This property contains information about the metadata record itself, as opposed to the resource the record describes. See Uses of dcat:CatalogRecord and https://github.com/Cross-Domain-Interoperability-Framework/Discovery/issues/13 for discussion on how to make assertion about the metadata record distinct from statements about the described resource. Use the dcat:CatalogRecord as additionalType to distinguish this schema:Dataset from the schema:Dataset about a described external resource. see <https://cross-domain-interoperability-framework.github.io/cdifbook/metadata/contentmodel.html#properties-for-metadata-management>. Introduction of this is novel for schema.org implementations.

**Optional properties from CDIF Core** <a id="optional-properties-from-cdif-core"></a>

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** Abstract describing the content, format, origin, quality or any other aspects of the resource that might be useful to future users evaluating the resource for usage.

### schema:additionalType

* **Cardinality:** Optional, Repeatable
* **Content:** string, [object reference](#object-reference), [DefinedTerm](#defined-term) or skos:Concept (an inline concept needs an `@id`); URI-shaped values must be `{"@id": "..."}` (see [URI-shape values](#uri-shape-values-in-propertyid-and-additionaltype))
* **Description:** Use to assert semantics for the JSON object using concepts from other vocabularies. Type assertions here are purely for semantic information, and do not imply presence of properties assigned to a class in some other vocabulary.

### schema:sameAs

* **Cardinality:** Optional, Repeatable
* **Content:** string, [object reference](#object-reference), or PropertyValue
* **Description:** Other identifiers for the dataset, as IRI references, literal strings, or structured identifiers using schema:PropertyValue.

### schema:version

* **Cardinality:** Optional
* **Content:** string or number
* **Description:** The version number or identifier for this dataset (text or numeric). The values should sort from oldest to newest using an alphanumeric sort on version strings

### schema:inLanguage

* **Cardinality:** Optional
* **Content:** string
* **Description:** The language of the dataset content. Use [ISO 639 code](https://www.loc.gov/standards/iso639-2/php/code_list.php) for language or language:locale

### schema:datePublished

* **Cardinality:** Optional
* **Content:** string, [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601)
* **Description:** ISO8601 formatted date (and optional time if relevant) when Dataset was made public.

### schema:relatedLink

* **Cardinality:** Optional, Repeatable
* **Content:** [LinkRole](#linkrole)
* **Description:** links to related resources; linkRelationship specifies how the resource is related. Use schema.org LinkRole type for values, with a linkRelationship and target that documents the url and encoding format of the linked content.

### schema:publishingPrinciples

* **Cardinality:** Optional, Repeatable
* **Content:** string, [object reference](#object-reference), or [LabeledLink](#labeled-link)
* **Description:** Policies related to maintenance, update, expected time to live, e.g. FDOF digitalObjectMutability, RDA digitalObjectPolicy, FDOF PersistencyPolicy. If an online resource documents the policies or a URI is used to identify the conditions, recommend using [LabeledLink](#labeled-link), implemented as schema:CreativeWork to provide a label (name) and an identifier (URI or URL).

### schema:keywords

* **Cardinality:** Optional, Repeatable
* **Content:** string, [object reference](#object-reference), [DefinedTerm](#defined-term) or skos:Concept
* **Description:** Keywords are an array of strings, an array of schema:DefinedTerms, or some combination of these. If you have information about a controlled vocabulary from which keywords come from, use schema:DefinedTerm to describe that keyword. This allowed variability complicates parsing the metadata record; recommend using DefinedTerm for all keywords if any of them are from a known vocabulary, otherwise an array of strings.

### schema:creator

* **Cardinality:** Optional, Repeatable
* **Content:** List of [object reference](#object-reference), [Person](#person), or [Organization](#organization)
* **Description:** Author or originator of intellectual content of dataset. Use the JSON-LD \@list construct to preserve author order. Use contributor with the Role property to specify other roles related to creation or stewardship of the resource.

### schema:contributor

* **Cardinality:** Optional, Repeatable
* **Content:** [object reference](#object-reference), [Person](#person), [Organization](#organization), or [Contributor](#contributor) (`schema:Role`)
* **Description:** Other parties who played a role in production of dataset. When the contributor's role can be stated, use a [Contributor](#contributor) `schema:Role`: it names the role in `schema:roleName` and holds the person or organisation in its own `schema:contributor`. Give a bare Person, Organization or object reference only when no role is known.

```json
"schema:contributor": [
  {
    "@type": ["schema:Role"],
    "schema:roleName": "data curator",
    "schema:contributor": {
      "@type": ["schema:Person"],
      "schema:name": "Ana Example"
    }
  }
]
```

### schema:publisher

* **Cardinality:** Optional
* **Content:** [object reference](#object-reference), [Person](#person), or [Organization](#organization)
* **Description:** Identify Party who made the dataset publicly available

### schema:provider

* **Cardinality:** Optional, Repeatable
* **Content:** [object reference](#object-reference), [Person](#person), or [Organization](#organization)
* **Description:** Party who maintains the distribution options for the dataset (i.e. the hosting web server). If there are multiple distributions from different providers, use the provider property on distribution/DataDownload. Contact information for the provider is important if there are malfunctions in the data access workflow.

### schema:funding

* **Cardinality:** Optional, Repeatable
* **Content:** [MonetaryGrant](#monetarygrant)
* **Description:** Acknowledgement for sources of financial or other material resources important for the creation of the described resource. Allows identification of specific funding instruments (grants, contracts, scholarships...) or institutions providing resources.

### prov:wasGeneratedBy

* **Cardinality:** Optional, Repeatable
* **Content:** prov:Activity whose `prov:used` items are strings or [object reference](#object-reference)s
* **Description:** Brief information about instruments, software or experimental protocols used. In CDIF Core each item is a minimal `prov:Activity`: its `@type` must include `prov:Activity`, and the only other property Core describes is `prov:used`, whose values are strings (an IRI or a free-text name) or object references. A fuller description of the activity, with agents, instruments, methods, times and chaining, is defined in the [CDIF Provenance profile](https://github.com/Cross-Domain-Interoperability-Framework/profile-provenance-draft/blob/main/CDIFProvenanceImplementationGuide.md#provwasgeneratedby).

```json
"prov:wasGeneratedBy": [
  {
    "@type": ["prov:Activity"],
    "prov:used": [
      "Malvern Mastersizer 3000 laser diffraction analyser",
      {"@id": "https://example.org/protocols/grain-size-v2"}
    ]
  }
]
```

### prov:wasDerivedFrom

* **Cardinality:** Optional, Repeatable
* **Content:** string, [object reference](#object-reference), [LabeledLink](#labeled-link)
* **Description:** Brief information about sources of data used in aggregate datasets. In CDIF Core a string, such as a bibliographic citation, or an object reference to the source is expected; a LabeledLink, implemented as schema:CreativeWork, is also accepted when a title, description and URL should be given.

**Properties added in Discovery Profile** <a id="properties-added-in-discovery-profile"></a>

### schema:measurementTechnique

* **Cardinality:** Optional, Repeatable
* **Content:** string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept (inline, with skos:prefLabel, skos:definition and skos:inScheme)
* **Description:** The technique, technology, or methodology used for measurement or determination of the dataset values.

### schema:variableMeasured

* **Cardinality:** Required, Repeatable
* **Content:** [PropertyValue-(variableMeasured)](#propertyvalue-variablemeasured) or [PropertyValueSpecification](#propertyvaluespecification), extended as [cdi:InstanceVariable](#cdiinstancevariable)
* **Description:** schema:variableMeasured is required. A record that declares data_description/2.0 conformance lists at least one variable, and a record whose schema:variableMeasured is non-empty must declare it (see [conformsTo](#dctermsconformsto-1)). Each variableMeasured item is a CDIF profile of the DDI-CDI InstanceVariable or RepresentedVariable classes. The item is typed `cdi:InstanceVariable` and `schema:PropertyValue` (or `schema:PropertyValueSpecification`), MUST carry `@id` and `schema:name`, and extends the basic Discovery `variableMeasured` shape with properties describing the variable's data type, role, source, value domain, weighting, and summary statistics. See [PropertyValue-(variableMeasured)](#propertyvalue-variablemeasured) for the schema.org base properties and [cdi:InstanceVariable](#cdiinstancevariable) for the CDIF extensions.

> **InstanceVariable across CDIF profiles.** The `schema:variableMeasured` item carries a different feature set depending on which CDIF profile a Dataset conforms to:
>
> | Profile | `@type` on the item | Carries value-domain properties (`cdif:takesSentinelValuesFrom`, `cdif:takesSubstantiveValuesFrom`)? | Notes |
> |---|---|---|---|
> | **Discovery** | `schema:PropertyValue` only | No | Lightweight: name, description, unit/code, propertyID, min/max. No CDIF additions. |
> | **Data Description** | `schema:PropertyValue` + `cdi:InstanceVariable` | **Yes** | The InstanceVariable carries the value-domain links and all of the variable-level properties below. |
> | **Data Structure** | `schema:PropertyValue` + `cdi:InstanceVariable` | **No** (disallowed at this level) | Value domains live on the `cdi:RepresentedVariable` inside the data structure's `cdi:DataStructureComponent`; the InstanceVariable links to it via `cdif:isDefinedByRepresentedVariable`. Whenever an InstanceVariable sets `cdif:isDefinedByRepresentedVariable`, whatever the linked RepresentedVariable carries, the SHACL rules forbid (`sh:maxCount 0`) `cdif:takesSubstantiveValuesFrom`, `cdif:takesSentinelValuesFrom`, `cdif:hasIntendedDataType`, `cdif:describedUnitOfMeasure`, `cdif:unitOfMeasureKind`, `cdif:measures`, `cdif:externalDefinition`, `cdif:usesConcept` and `cdif:definition` on the InstanceVariable (`cdifd:InstanceVariableRepresentedVariableExclusivityShape` in `dataDescriptionRules.shacl`). `cdif:role`, `cdif:qualifies` and `cdif:simpleUnitOfMeasure` are not restricted. |
>
> In practice this means: a Discovery-only consumer reads only the schema.org/PropertyValue shape; a Data Description consumer additionally interprets the `cdi:InstanceVariable` properties below; a Data Structure consumer interprets the InstanceVariable as a pointer (via `cdif:isDefinedByRepresentedVariable`) into a richer DDI-CDI structural description that lives alongside it.

### schema:spatialCoverage

* **Cardinality:** Optional, Repeatable
* **Content:** [Place](#place)
* **Description:** specifies the spatial extent to which the resource content is relevant. Can be expressed with a simple text place name, a place name from an identified gazetteer (using schema: [DefinedTerm](#defined-term)), a point location, a bounding box (.e.g. for a map extent), a line (e.g. a ship track or foot traverse), or a general geometry. Registered place names from a gazetteer or a simple bounding box are widely recognised and indexed approaches used by spatially aware metadata aggregators.

### schema:temporalCoverage

* **Cardinality:** Optional, Repeatable
* **Content:** string (ISO 8601) or [time:ProperInterval](#timeproper-interval)
* **Description:** The time interval during which data was collected or observations were made; or a time period that an activity or collection is linked to intellectually or thematically (for example, 1997 to 1998; the 18th century) (see https://documentation.ardc.edu.au/display/DOC/Temporal+coverage). For documentation of Earth Science, Palaeobiology or Palaeontology datasets, we are interested in the second case\-- the time period that data are linked to thematically. NOTE---the implementation of temporal intervals uses OWL Time, so the context must include \"time\": [http://www.w3.org/2006/time#](http://www.w3.org/2006/time). A string is an ISO 8601 calendar date, dateTime, or time interval with calendar date bounds (e.g. '2018-01-22/2018-03-01'). Use a time:ProperInterval for an interval bounded by named eras or numeric ages, or for a calendar-date interval that needs a description.

### dqv:hasQualityMeasurement

* **Cardinality:** Optional, Repeatable
* **Content:** [dqv:QualityMeasurement](#dqvqualitymeasurement)
* **Description:** Quality measurements reported to assess the resource. Reported with a measurement type, specified by name, an [object reference](#object-reference) or as a [DefinedTerm](#defined-term), and the reported result of the quality measure, either as a string or a number.

**Properties added in Data Description Profile** <a id="properties-added-in-data-description-profile"></a>

### cdif:hasPrimaryKey

* **Cardinality:** Optional
* **Content:** [cdif:PrimaryKey](#cdifprimarykey)
* **Description:** Primary key of the dataset: a `cdif:PrimaryKey` whose `cdif:isComposedOf` is an ordered list of `cdi:ComponentPosition` wrappers. Each wrapper carries `cdif:indexes` (an `@id`-reference to the `cdi:InstanceVariable` at that position, drawn from `schema:variableMeasured`) and `cdif:value` (the 1-based integer position in the key, default `1`). Together the wrappers identify each data instance. Matches the canonical DDI-CDI PrimaryKey structure defined in `ddi-cdif-data-structure`.

### cdif:statistics

* **Cardinality:** Optional, Repeatable
* **Content:** [cdi:Statistics](#cdistatistics), [cdi:CategoryStatistics](#cdicategorystatistics), or [cdi:StatisticsCollection](#cdistatisticscollection); inline or `@id`-reference
* **Description:** Summary statistics describing the dataset's values. Each entry is a `cdi:Statistics` bundle (one or more Statistic value objects, optionally weighted by an InstanceVariable), a `cdi:CategoryStatistics` (per-category statistics), or a `cdi:StatisticsCollection` (groups multiple Statistics nodes and records which InstanceVariables they index). Either inline a node here, or use an `@id`-reference to one declared elsewhere in the document.

## cdi:CategoryStatistics

[^ Back to TOC](#table-of-contents)

Statistics for a specific Category of an instance variable within a dataset. A specialization of [cdi:Statistics](#cdistatistics): it has every Statistics property and adds `cdif:for`. It is a member of a [cdi:StatisticsCollection](#cdistatisticscollection), beside the Statistics bundles.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri|
|`cdif:for`|**Required**|string, schema:DefinedTerm, skos:Concept or object reference ([cdifConceptOrTermOrString](#cdifconceptortermorstring))|
|`cdif:statistic`|**Required**, Repeatable|Array (at least one item) of inline Statistic value objects|
|`@id`|Optional|string.uri|
|`cdif:typeOfStatistic`|Optional|[cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|
|`cdif:hasWeight`|Optional|[object reference](#object-reference) (`@id` only)|
|`cdif:appliesTo`|Optional, Repeatable|Array (at least one item) of [object reference](#object-reference)s (`@id` only)|

### @id

* **Cardinality:** Optional
* **Content:** string.uri
* **Description:** Identifier for this CategoryStatistics node.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri
* **Description:** MUST include `cdi:CategoryStatistics`.

### cdif:for

* **Cardinality:** Required
* **Content:** string, schema:DefinedTerm, skos:Concept or object reference ([cdifConceptOrTermOrString](#cdifconceptortermorstring))
* **Description:** The category this CategoryStatistics is for: a string, a defined term, a `skos:Concept`, or an `@id` reference to one.

### cdif:statistic

* **Cardinality:** Required, Repeatable
* **Content:** Array (at least one item) of inline Statistic value objects
* **Description:** Per-category Statistic value objects. May be repeated to provide unweighted or weighted values and different computation bases. A Statistic has no identity, so it cannot be given as an object reference.

### cdif:typeOfStatistic

* **Cardinality:** Optional
* **Content:** [cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** Controlled-vocabulary entry naming the kind of statistic.

### cdif:hasWeight

* **Cardinality:** Optional
* **Content:** [object reference](#object-reference) (`@id` only)
* **Description:** The InstanceVariable whose values were used as weights: a single object reference to a variable declared in `schema:variableMeasured`. An inline variable is not permitted.

### cdif:appliesTo

* **Cardinality:** Optional, Repeatable
* **Content:** Array (at least one item) of [object reference](#object-reference)s (`@id` only)
* **Description:** CDIF addition (not in canonical DDI-CDI): the InstanceVariable(s) this CategoryStatistics summarises -- the "what these numbers describe" link. Each item references an InstanceVariable declared in `schema:variableMeasured`; inline variables are not permitted.

## cdi:Statistics

[^ Back to TOC](#table-of-contents)

A  named bundle of one or more Statistic value objects for an instance variable, optionally weighted. A per-category result is a [cdi:CategoryStatistics](#cdicategorystatistics), which sits beside the Statistics in the same [cdi:StatisticsCollection](#cdistatisticscollection).

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri|
|`cdif:statistic`|**Required**, Repeatable|Array of Statistic value objects|
|`@id`|Optional|string.uri|
|`cdif:typeOfStatistic`|Optional|[cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|
|`cdif:hasWeight`|Optional|[object reference](#object-reference) (`@id` only)|
|`cdif:appliesTo`|Optional, Repeatable|Array (at least one item) of [object reference](#object-reference)s (`@id` only)|

### @id

* **Cardinality:** Optional
* **Content:** string.uri
* **Description:** Identifier for this Statistics node.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri
* **Description:** MUST include `cdi:Statistics`.

### cdif:statistic

* **Cardinality:** Required, Repeatable
* **Content:** Array of Statistic value objects
* **Description:** The value of the identified type of statistic. May be repeated to provide unweighted or weighted values and different computation bases.

### cdif:typeOfStatistic

* **Cardinality:** Optional
* **Content:** [cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** Controlled-vocabulary entry naming the kind of statistic -- e.g. mean, median, count, sum, stdDev.

### cdif:hasWeight

* **Cardinality:** Optional
* **Content:** [object reference](#object-reference) (`@id` only)
* **Description:** The InstanceVariable whose values were used as weights when computing the Statistic entries: a single object reference to a variable declared in `schema:variableMeasured`. An inline variable is not permitted.

### cdif:appliesTo

* **Cardinality:** Optional, Repeatable
* **Content:** Array (at least one item) of [object reference](#object-reference)s (`@id` only)
* **Description:** CDIF addition (not in canonical DDI-CDI): the InstanceVariable(s) this Statistics bundle summarises -- the per-bundle "what these numbers describe" link. Each item references an InstanceVariable declared in `schema:variableMeasured`; inline variables are not permitted.

## cdif:EnumerationDomain

[^ Back to TOC](#table-of-contents)

vocabulary documented as an enumerated value domain — typically a SKOS ConceptScheme listing the allowed values for a `cdif:SubstantiveValueDomain` or `cdif:SentinelValueDomain`. Provides a named extension point so that an EnumerationDomain can either declare an external concept scheme via `cdif:references` or be defined inline.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri array, MUST contain `cdif:EnumerationDomain`|
|`schema:description`|Required if no `cdif:references`|string|
|`cdif:references`|Required unless `schema:description` is given|SKOS ConceptScheme inline, or [object reference](#object-reference)|
|`@id`|Optional|string.uri|
|`schema:identifier`|Optional|[Identifier](#propertyvalue-identifier)|
|`schema:name`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri array, MUST contain `cdif:EnumerationDomain`

### @id

* **Cardinality:** Optional
* **Content:** string.uri

### schema:identifier

* **Cardinality:** Optional
* **Content:** [Identifier](#propertyvalue-identifier)
* **Description:** Identifier for this enumerated (categorical) domain.

### schema:name

* **Cardinality:** Optional
* **Content:** string
* **Description:** Human-understandable name (linguistic signifier, word, phrase, or mnemonic) for the domain.

### schema:description

* **Cardinality:** Required if no `cdif:references`
* **Content:** string
* **Description:** Prose statement of the values this domain admits, so that a domain naming no codelist still says what it enumerates.

### cdif:references

* **Cardinality:** Required unless `schema:description` is given
* **Content:** SKOS ConceptScheme inline, or [object reference](#object-reference)
* **Description:** The codelist whose notation values define the allowed values of this enumeration domain.

## cdif:PrimaryKey

[^ Back to TOC](#table-of-contents)

The CDIF profile of DDI-CDI PrimaryKey: an ordered set of `cdi:InstanceVariable` references that uniquely identify a data instance. Used as the value of [cdif:hasPrimaryKey](#cdifhasprimarykey) on the root Dataset. Each variable's position in the key is recorded with an explicit `cdi:ComponentPosition` wrapper carrying `cdif:indexes` (the variable) and `cdif:value` (the integer position), matching the canonical DDI-CDI PrimaryKey structure defined in `ddi-cdif-data-structure`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri|
|`cdif:isComposedOf`|**Required**, Repeatable|Array of `cdi:ComponentPosition` wrappers|
|`@id`|Optional|string.uri|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri
* **Description:** MUST include `cdif:PrimaryKey`.

### @id

* **Cardinality:** Optional
* **Content:** string.uri
* **Description:** Identifier for this Key node.

### cdif:isComposedOf

* **Cardinality:** Required, Repeatable
* **Content:** Array of `cdi:ComponentPosition` wrappers
* **Description:** Ordered list of `cdi:ComponentPosition` wrappers, one per key component. Each wrapper holds a `cdif:value` (the 1-based integer position, default `1`) for its position, and `cdif:indexes` (an `@id`-reference to the variable used at that position in the key -- an inline variable definition is **not** permitted)

## cdif:SentinelValueDomain

[^ Back to TOC](#table-of-contents)

The set of sentinel (missing / not-applicable / refusal / etc.) codes for an InstanceVariable, distinct from the substantive values the variable takes. Used as the value of `cdif:takesSentinelValuesFrom`. Same shape as `cdif:SubstantiveValueDomain` but typed `cdif:SentinelValueDomain` and intended for the non-substantive value codes (so survey "Don't know" / "Refused" codes, sensor `-9999`-style fill values, etc. are represented separately from valid measurements).

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri array, MUST contain `cdif:SentinelValueDomain`|
|`cdif:takesValuesFrom`|Choice-at least one of cdif:recommendedDataType, cdif:takesValuesFrom is required|[cdif:EnumerationDomain](#cdifenumerationdomain) inline, or [object reference](#object-reference)|
|`cdif:recommendedDataType`|Choice-at least one of cdif:recommendedDataType, cdif:takesValuesFrom is required; Repeatable|[xsdDataType](#xsddatatype)|
|`@id`|Optional|string.uri|
|`cdif:displayLabel`|Optional, Repeatable|array of: string or language-tagged value (`@value` with `@language`)|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri array, MUST contain `cdif:SentinelValueDomain`

### @id

* **Cardinality:** Optional
* **Content:** string.uri

### cdif:takesValuesFrom

* **Cardinality:** Choice-at least one of cdif:recommendedDataType, cdif:takesValuesFrom is required
* **Content:** [cdif:EnumerationDomain](#cdifenumerationdomain) inline, or [object reference](#object-reference)
* **Description:** Enumerated list of sentinel codes (e.g., a SKOS concept scheme of missing-value codes).

### cdif:displayLabel

* **Cardinality:** Optional, Repeatable
* **Content:** array of: string or language-tagged value (`@value` with `@language`)
* **Description:** A human-readable display label for the object for use in user interfaces.

### cdif:recommendedDataType

* **Cardinality:** Choice-at least one of cdif:recommendedDataType, cdif:takesValuesFrom is required; Repeatable
* **Content:** [xsdDataType](#xsddatatype)
* **Description:** One or more XSD data type tokens recommended for values from this domain. Required if `cdif:takesValuesFrom` is not provided; a SubstantiveValueDomain node MUST carry at least one of `cdif:takesValuesFrom` or `cdif:recommendedDataType`.

## cdi:StatisticsCollection

[^ Back to TOC](#table-of-contents)

Groups one or more `cdi:Statistics` or `cdi:CategoryStatistics` nodes. A typical use is a dataset-level collection holding row-count / mean / stddev Statistics for each measured variable. Referenced from a cdi:InstanceVariable via `cdif:isDescribedByStatisticsCollection`, or from the root Dataset via `cdif:statistics`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri|
|`cdif:hasStatistics`|**Required**, Repeatable|[cdi:Statistics](#cdistatistics), [cdi:CategoryStatistics](#cdicategorystatistics) or [object reference](#object-reference)|
|`@id`|Optional|string.uri|
|`cdif:hasWeight`|Optional|[object reference](#object-reference) (`@id` only)|
|`cdif:indexedBy`|Optional, Repeatable|Array (at least one item) of [object reference](#object-reference)s (`@id` only)|

### @id

* **Cardinality:** Optional
* **Content:** string.uri
* **Description:** Identifier for this StatisticsCollection node.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri
* **Description:** MUST include `cdi:StatisticsCollection`.

### cdif:hasStatistics

* **Cardinality:** Required, Repeatable
* **Content:** [cdi:Statistics](#cdistatistics), [cdi:CategoryStatistics](#cdicategorystatistics) or [object reference](#object-reference)
* **Description:** Array (at least one item) of [cdi:Statistics](#cdistatistics) bundles and [cdi:CategoryStatistics](#cdicategorystatistics) nodes carried by this collection, each inline or an object reference (`@id`). `cdif:` namespaced and target-suffixed because the DDI-CDI `cdi:has` association is polymorphic.

### cdif:hasWeight

* **Cardinality:** Optional
* **Content:** [object reference](#object-reference) (`@id` only)
* **Description:** The InstanceVariable whose values were used as weights when computing the statistics in this collection: a single object reference to a variable declared in `schema:variableMeasured`. An inline variable is not permitted.

### cdif:indexedBy

* **Cardinality:** Optional, Repeatable
* **Content:** Array (at least one item) of [object reference](#object-reference)s (`@id` only)
* **Description:** CDIF addition (not in canonical DDI-CDI): the InstanceVariable(s) the contained Statistics index -- the collection-level coordinate space. Each item references an InstanceVariable declared in `schema:variableMeasured`; inline variables are not permitted.

## cdif:SubstantiveValueDomain

[^ Back to TOC](#table-of-contents)

The set of valid, meaningful values an InstanceVariable can take — distinct from sentinel (missing/not-applicable) codes, which live on a sibling `cdif:SentinelValueDomain`. Used as the value of `cdif:takesSubstantiveValuesFrom`. A single SubstantiveValueDomain node provides EITHER `cdif:takesValuesFrom` (an enumerated list of allowed values) OR `cdif:recommendedDataType` (one or more XSD data type tokens), or both.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri array, MUST contain `cdif:SubstantiveValueDomain`|
|`cdif:takesValuesFrom`|Choice-at least one of cdif:recommendedDataType, cdif:takesValuesFrom is required|[cdif:EnumerationDomain](#cdifenumerationdomain) inline, or [object reference](#object-reference)|
|`cdif:recommendedDataType`|Choice-at least one of cdif:recommendedDataType, cdif:takesValuesFrom is required; Repeatable|[xsdDataType](#xsddatatype)|
|`@id`|Optional|string.uri|
|`cdif:displayLabel`|Optional, Repeatable|array of: string or language-tagged value (`@value` with `@language`)|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri array, MUST contain `cdif:SubstantiveValueDomain`

### @id

* **Cardinality:** Optional
* **Content:** string.uri
* **Description:** Identifier for this SubstantiveValueDomain node, used when the same domain is referenced from multiple InstanceVariables.

### cdif:takesValuesFrom

* **Cardinality:** Choice-at least one of cdif:recommendedDataType, cdif:takesValuesFrom is required
* **Content:** [cdif:EnumerationDomain](#cdifenumerationdomain) inline, or [object reference](#object-reference)
* **Description:** Enumerated list of allowed substantive values. Use when the value set is a closed vocabulary; combine with `cdif:recommendedDataType` to additionally constrain the data type.

### cdif:displayLabel

* **Cardinality:** Optional, Repeatable
* **Content:** array of: string or language-tagged value (`@value` with `@language`)
* **Description:** A human-readable display label for the object for use in user interfaces.

### cdif:recommendedDataType

* **Cardinality:** Choice-at least one of cdif:recommendedDataType, cdif:takesValuesFrom is required; Repeatable
* **Content:** [xsdDataType](#xsddatatype)
* **Description:** One or more XSD data type tokens recommended for values from this domain. Required if `cdif:takesValuesFrom` is not provided; a SubstantiveValueDomain node MUST carry at least one of `cdif:takesValuesFrom` or `cdif:recommendedDataType`.

## cdi:InstanceVariable

[^ Back to TOC](#table-of-contents)

A `schema:variableMeasured` item at the Data Description level is a CDIF profile of the DDI-CDI InstanceVariable / RepresentedVariable / ConceptualVariable classes. It composes the basic Discovery `variableMeasured` shape ([PropertyValue-(variableMeasured)](#propertyvalue-variablemeasured)) and extends it with properties describing the variable's data type, role, source, value domain, weighting, and summary statistics. The schema.org base properties on PropertyValue (`@id`, `schema:name`, `schema:description`, `schema:alternateName`, `schema:propertyID`, `schema:measurementTechnique`, `schema:unitText`, `schema:unitCode`, `schema:minValue`, `schema:maxValue`, `schema:url`) remain available unchanged; the additions below are CDIF-specific.

	The legacy anchor `#sec-cdifvariablemeasured` is retained on this section for backward-compatible links; the class is typed *cdi:InstanceVariable*, and its JSON Schema building block is cdifInstanceVariable.

|property|cardinality|content|
|-|-|-|
|`@id`|**Required**|string.uri|
|`@type`|**Required**, Repeatable|string.uri|
|`schema:name`|**Required**|string|
|`cdif:qualifies`|Required if `cdif:role` is `Attribute`, otherwise Optional|[object reference](#object-reference)|
|`cdif:physicalDataType`|Optional|[cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|
|`cdif:role`|Optional|string (controlled-vocabulary entry)|
|`cdif:simpleUnitOfMeasure`|Optional|string, [DefinedTerm](#defined-term), or [skos:Concept](#cdifconceptorterm)|
|`cdif:usesConcept`|Optional, Repeatable|Array of [cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|
|`cdif:isDescribedByStatisticsCollection`|Optional|[cdi:StatisticsCollection](#cdistatisticscollection) or [object reference](#object-reference)|
|`cdif:function`|Optional, Repeatable|Array of [cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|
|`cdif:platformType`|Optional|[cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|
|`cdif:source`|Optional|[object reference](#object-reference) or string|
|`cdif:hasIntendedDataType`|Optional|[xsdDataType](#xsddatatype), [DefinedTerm](#defined-term), or [skos:Concept](#cdifconceptorterm)|
|`cdif:describedUnitOfMeasure`|Optional|string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|
|`cdif:takesSentinelValuesFrom`|Optional, Repeatable|[cdif:SentinelValueDomain](#cdifsentinelvaluedomain) inline, or [object reference](#object-reference) (`@id` only)|
|`cdif:takesSubstantiveValuesFrom`|Optional|[cdif:SubstantiveValueDomain](#cdifsubstantivevaluedomain) inline, or [object reference](#object-reference) (`@id` only)|

### @id

* **Cardinality:** Required
* **Content:** string.uri
* **Description:** URI identifier for the variable; the target of `cdif:formatsInstanceVariable` references in physical mappings and of `cdif:indexes` references in keys.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri
* **Description:** MUST include `cdi:InstanceVariable`, and `schema:PropertyValue` or `schema:PropertyValueSpecification`. Additional types may be included.

### schema:name

* **Cardinality:** Required
* **Content:** string
* **Description:** String label associated with the variable in the dataset serialisation. Inherited from PropertyValue; the other schema:PropertyValue properties of a variable are described in [PropertyValue-(variableMeasured)](#propertyvalue-variablemeasured) and the [Polymorphism of PropertyValue](#polymorphism-of-propertyvalue) table.

### cdif:physicalDataType

* **Cardinality:** Optional
* **Content:** [cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** Identifier or name for the data type concept describing the physical representation of values for this variable.

### cdif:role

* **Cardinality:** Optional
* **Content:** string (controlled-vocabulary entry)
* **Description:** Specifies the role this variable plays in a data structure. Common values: `UnitIdentifier` (names the unit a row describes), `Measure` (holds observed/derived values), `Attribute` (qualifies an observation), `Dimension` (addresses a position in a multi-dimensional value space).

### cdif:simpleUnitOfMeasure

* **Cardinality:** Optional
* **Content:** string, [DefinedTerm](#defined-term), or [skos:Concept](#cdifconceptorterm)
* **Description:** Simple text-based unit of measure for the values of this variable. For a controlled-vocabulary unit entry, use `cdif:describedUnitOfMeasure` instead.

### cdif:usesConcept

* **Cardinality:** Optional, Repeatable
* **Content:** Array of [cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** The concept(s) this variable measures or represents. Narrower than `schema:propertyID`, which names the property a PropertyValue states. Not a link to a RepresentedVariable: to link the variable to a RepresentedVariable, use `cdif:isDefinedByRepresentedVariable`. Named `cdif:uses` until 2026-12-01.

### cdif:isDescribedByStatisticsCollection

* **Cardinality:** Optional
* **Content:** [cdi:StatisticsCollection](#cdistatisticscollection) or [object reference](#object-reference)
* **Description:** The StatisticsCollection holding summary / category statistics for this InstanceVariable (InstanceVariable.isDescribedBy). `cdif:` namespaced and target-suffixed because the DDI-CDI `isDescribedBy` association is polymorphic.

### cdif:function

* **Cardinality:** Optional, Repeatable
* **Content:** Array of [cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** Immutable characteristic of the variable such as geographic designator, weight, temporal designation, etc. (InstanceVariable.function).

### cdif:platformType

* **Cardinality:** Optional
* **Content:** [cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** The application or technical system context in which the variable has been realised -- typically a statistical processing package or processing environment (InstanceVariable.platformType).

### cdif:source

* **Cardinality:** Optional
* **Content:** [object reference](#object-reference) or string
* **Description:** Reference capturing provenance information for this InstanceVariable (InstanceVariable.source).

### cdif:hasIntendedDataType

* **Cardinality:** Optional
* **Content:** [xsdDataType](#xsddatatype), [DefinedTerm](#defined-term), or [skos:Concept](#cdifconceptorterm)
* **Description:** The physical datatype intended to be used for values of this variable. Supports the optional use of an external controlled vocabulary.Recommended values are XML Schema datatypes; see [xsdDataType](#xsddatatype)

### cdif:describedUnitOfMeasure

* **Cardinality:** Optional
* **Content:** string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** The unit in which the data values are measured (kg, pound, euro), expressed as a value from a controlled system of entries (i.e., QDT). Supports the provision of an identifier for the entry in the authoritative source (a URI, etc.), and the specific vocabulary.

### cdif:takesSentinelValuesFrom

* **Cardinality:** Optional, Repeatable
* **Content:** [cdif:SentinelValueDomain](#cdifsentinelvaluedomain) inline, or [object reference](#object-reference) (`@id` only)
* **Description:** Sentinel (missing / not-applicable) value domain(s) for this variable. Added at the Data Description profile level; not present at the Discovery level; disallowed at the Data Structure level where the property lives on the RepresentedVariable.

### cdif:takesSubstantiveValuesFrom

* **Cardinality:** Optional
* **Content:** [cdif:SubstantiveValueDomain](#cdifsubstantivevaluedomain) inline, or [object reference](#object-reference) (`@id` only)
* **Description:** Specifies the set of substantive values for this variable - the set of valid, meaningful values. A single SubstantiveValueDomain or object reference to a SubstantiveValueDomain (not an array).

### cdif:qualifies

* **Cardinality:** Required if `cdif:role` is `Attribute`, otherwise Optional
* **Content:** [object reference](#object-reference)
* **Description:** Reference to another variable in this dataset that this variable qualifies (provides additional context for; e.g. a measurement-channel attribute qualifying a measure variable).

## CdifPhysicalMapping

[^ Back to TOC](#table-of-contents)

Defines the physical realisation of one field in a tabular or structured dataset distribution — the column index (for tabular), the locator (for structured/hierarchical formats like NetCDF/HDF5), the physical type, format pattern, length, null sequence, defaults, etc., and a `cdif:formatsInstanceVariable` reference linking the column or path back to the `cdi:InstanceVariable` it realises in the parent dataset's `schema:variableMeasured`. Each item in a distribution's `cdif:hasPhysicalMapping` array is one CdifPhysicalMapping node. When a WebAPI distribution's `schema:potentialAction/schema:result` carries `cdif:hasPhysicalMapping`, the same shape applies to the response columns and the same `@id`s are referenced (a WebAPI response is another physical realisation of the same conceptual variables; do not redeclare the InstanceVariables themselves on the result).

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include `cdif:PhysicalMapping`, `cdif:TextMapping` or `cdif:LocatorMapping`|
|`cdif:index`|Required if `@type` is `cdif:TextMapping` for a `cdi:TabularTextDataSet`|integer (≥ 0)|
|`cdif:locator`|Required if `@type` is `cdif:LocatorMapping` for a `cdi:StructuredDataSet`|string|
|`cdif:format`|Optional|string|
|`cdif:physicalDataType`|Optional|[cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|
|`cdif:formatsInstanceVariable`|Optional (SHACL warns if absent)|[object reference](#object-reference) (`@id` to a `schema:variableMeasured` item on the parent Dataset)|
|`cdif:length`|Optional|integer|
|`cdif:nullSequence`|Optional|string|
|`cdif:defaultValue`|Optional|string|
|`cdif:scale`|Optional|integer|
|`cdif:decimalPositions`|Optional|integer|
|`cdif:minimumLength`, `cdif:maximumLength`|Optional|integer|
|`cdif:isRequired`|Optional, default `false`|boolean|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include `cdif:PhysicalMapping`, `cdif:TextMapping` or `cdif:LocatorMapping`
* **Description:** Type of the mapping. A column of a delimited or fixed-width text file is a `cdif:TextMapping`; a field located by a path in a structured file is a `cdif:LocatorMapping`; any other mapping is a `cdif:PhysicalMapping`.

### cdif:index

* **Cardinality:** Required if `@type` is `cdif:TextMapping` for a `cdi:TabularTextDataSet`
* **Content:** integer (≥ 0)
* **Description:** Non-negative integer that orders the fields in the data structure (column number, 0-based). Required for `cdi:TabularTextDataSet`; for `cdi:StructuredDataSet` use `cdif:locator` instead.

### cdif:locator

* **Cardinality:** Required if `@type` is `cdif:LocatorMapping` for a `cdi:StructuredDataSet`
* **Content:** string
* **Description:** Path to the field inside a structured (hierarchical) physical container — for example a NetCDF/HDF5 group path like `/measurements/intensity`, a JSON Pointer, or a Zarr array path. Used in place of `cdif:index` for `cdi:StructuredDataSet` distributions where column-order positioning does not apply.

### cdif:format

* **Cardinality:** Optional
* **Content:** string
* **Description:** Format pattern for the field — for numbers a token like `decimal`, `scientific`, `integer`; for dates a pattern such as `YYYY/MM` or `YYYY-MM-DDTHH:mm:ssZ`; for booleans the literal token(s) used; etc.

### cdif:physicalDataType

* **Cardinality:** Optional
* **Content:** [cdifConceptOrTermOrString](#cdifconceptortermorstring): string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** Name of the physical data type for the field as it appears in the file (e.g., `float64`, `int32`, `string`, `dateTime`). Distinct from `cdif:hasIntendedDataType` on the InstanceVariable, which is the conceptual data type.

### cdif:formatsInstanceVariable

* **Cardinality:** Optional (SHACL warns if absent)
* **Content:** [object reference](#object-reference) (`@id` to a `schema:variableMeasured` item on the parent Dataset)
* **Description:** Links this column / path back to the `cdi:InstanceVariable` it physically realises. The `@id` MUST match the `@id` of an item in the parent dataset's `schema:variableMeasured`. SHACL warns if missing (the link is what makes the mapping useful).

### cdif:length

* **Cardinality:** Optional
* **Content:** integer
* **Description:** Column width for fixed-width tabular text.

### cdif:nullSequence

* **Cardinality:** Optional
* **Content:** string
* **Description:** Literal token that represents a null/missing value for this field (e.g., `NA`, `-9999`, empty string). Becomes the null annotation for the described column.

### cdif:defaultValue

* **Cardinality:** Optional
* **Content:** string
* **Description:** Default value substituted when the field is empty.

### cdif:scale

* **Cardinality:** Optional
* **Content:** integer
* **Description:** Scale factor to apply to stored values to recover the conceptual value.

### cdif:decimalPositions

* **Cardinality:** Optional
* **Content:** integer
* **Description:** Number of decimal positions (digits after the decimal separator) used to encode the value.

### cdif:minimumLength, cdif:maximumLength

* **Cardinality:** Optional
* **Content:** integer
* **Description:** Bounds on the textual length of values for this field.

### cdif:isRequired

* **Cardinality:** Optional, default `false`
* **Content:** boolean
* **Description:** Whether a non-null value MUST be present in each row for this field.

## ContactPoint

[^ Back to TOC](#table-of-contents)

Information about how to communicate with a person or organisation. CDIF only includes e-mail in its schema.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include 'ContactPoint'|
|`schema:email`|Required if no url|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include 'ContactPoint'

### schema:email

* **Cardinality:** Required if no url
* **Content:** string
* **Description:** A contact point must give an email or a schema:url; email is required unless a url is given. Use missing@example.org if e-mail address is not available. Recommend using position-based contact point because people move around.

## Contributor

[^ Back to TOC](#table-of-contents)

For more granularity on how an agent contributed to a resource, use schema:Role. The schema.org documentation does not state that the Role type is an expected data type for the contributor property, but that is addressed in this blog post (http://blog.schema.org/2014/06/introducing-role.html). see also [ESIPfed Science on Schema.org roles of people note](https://github.com/ESIPFed/science-on-schema.org/blob/develop/guides/Dataset.md#roles-of-people).

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include 'Role'|
|`schema:roleName`|**Required**|string, [DefinedTerm](#defined-term)|
|`schema:contributor`|Choice-at least one of schema:contributor, schema:agent, schema:participant is required|[object reference](#object-reference), [Person](#person) or [Organization](#organization)|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include 'Role'
* **Description:** rdf:type

### schema:roleName

* **Cardinality:** Required
* **Content:** string, [DefinedTerm](#defined-term)
* **Description:** term that specifies the relationship between the contributor and the described resource.

### schema:contributor

* **Cardinality:** Choice-at least one of schema:contributor, schema:agent, schema:participant is required
* **Content:** [object reference](#object-reference), [Person](#person) or [Organization](#organization)
* **Description:** a person or organisation that has contributed in some way to the creation, publication or maintenance of the described resource; optionally with an assigned role.

## Data Download

[^ Back to TOC](#table-of-contents)

file-based access to a resource via URL; the DataDownload object provides a link to get the resource content, along with information about the serialisation format and conventions used.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include 'DataDownload', other types optional|
|`schema:contentUrl`|Required unless the distribution is also typed `schema:Collection`|string.uri|
|`@id`|Optional|string:uri|
|`schema:name`|Optional|string|
|`schema:description`|Optional|string|
|`schema:encodingFormat`|Optional, Repeatable|string:MIME Type|
|`spdx:checksum`|Optional|[spdx:Checksum](#spdxchecksum-1)|
|`dcterms:conformsTo`|Optional, Repeatable|[object reference](#object-reference)|
|`schema:provider`|Optional, Repeatable|[object reference](#object-reference), [Person](#person), or [Organization](#organization)|
|`cdif:characterSet`|Optional|string|

### @id

* **Cardinality:** Optional
* **Content:** string:uri
* **Description:** Graph node identifiers are only necessary if the node content will be referenced in other places

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include 'DataDownload', other types optional
* **Description:** This is the rdf:type.

### schema:contentUrl

* **Cardinality:** Required unless the distribution is also typed `schema:Collection`
* **Content:** string.uri
* **Description:** Expected to be an http uri that will directly GET the content of the resource described by this metadata record, in the format specified by the encodingFormat property, and conforming to any specifications identified in the dcterms:conformsTo property.

### schema:name

* **Cardinality:** Optional
* **Content:** string
* **Description:** String to identify this download option in user interface

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** string providing information to document this download option in user interface

### schema:encodingFormat

* **Cardinality:** Optional, Repeatable
* **Content:** string:MIME Type
* **Description:** Identifier for format from a registry

### spdx:checksum

* **Cardinality:** Optional
* **Content:** [spdx:Checksum](#spdxchecksum-1)
* **Description:** Checksum string that is \'footprint\' of the described file to enable testing for file modification. Algorithm used is specified by spdx:algorithm property.

### dcterms:conformsTo

* **Cardinality:** Optional, Repeatable
* **Content:** [object reference](#object-reference)
* **Description:** An identifier for a specification that the distribution conforms to. Recommended to enable machine-actionable data access. The target download might conform to more that one profile specification.

### schema:provider

* **Cardinality:** Optional, Repeatable
* **Content:** [object reference](#object-reference), [Person](#person), or [Organization](#organization)
* **Description:** The agent responsible for access to the described resource. Use contact for this agent to report access problems.

### cdif:characterSet

* **Cardinality:** Optional
* **Content:** string
* **Description:** The character set used in the distribution file (e.g. `UTF-8`, `ASCII`, `ISO-8859-1`). Aids parsers in decoding the byte stream correctly.

> **Note:** File size is recorded with the Core `schema:contentSize` property (a string, e.g. `'2.5 MB'` or a byte count) on the DataDownload distribution. The earlier `cdi:fileSize` / `cdi:fileSizeUofM` properties have been removed.

A schema:DataDownload distribution should additionally be typed cdi:PhysicalDataSet or one of its subclasses, cdi:TabularTextDataSet or cdi:StructuredDataSet (not enforced by the JSON Schema). The two subclasses add the following.

### cdi:TabularTextDataSet

- A distribution whose @type also contains cdi:TabularTextDataSet is a delimited or fixed-width text file (CSV, TSV, fixed-width). It **requires** cdif:hasPhysicalMapping (per-field mappings are cdif:TextMapping), and exactly one of cdif:isDelimited / cdif:isFixedWidth must be present with the value true (if the other is present it must be false; the cdif:isDelimited default of true does not count, so a delimited file states `cdif:isDelimited: true`). Optional layout properties: cdif:arrayBase (integer, default 1), cdif:commentPrefix (string), cdif:delimiter (string), cdif:escapeCharacter (string), cdif:hasHeader (boolean, default true), cdif:headerIsCaseSensitive (boolean, default false), cdif:headerRowCount (integer, default 1), cdif:isDelimited (boolean), cdif:isFixedWidth (boolean), cdif:lineTerminator (array of string), cdif:nullSequence (string), cdif:quoteCharacter (string, default `"`), cdif:skipBlankRows (boolean, default false), cdif:skipDataColumns (integer, default 0), cdif:skipInitialSpace (boolean), cdif:skipRows (integer, default 0), cdif:tableDirection {Auto, Ltr, Rtl}, cdif:textDirection {Auto, Inherit, Ltr, Rtl}, cdif:treatConsecutiveDelimitersAsOne (boolean, default false), cdif:trim {Both, End, Neither, Start}.

### cdi:StructuredDataSet

- A distribution whose @type also contains cdi:StructuredDataSet is a structured (hierarchical) document such as XML or JSON. It may carry cdif:encoding, the character encoding / serialisation of the document (e.g., utf-8, application/json; type: string). Its fields are located with cdif:LocatorMapping items in cdif:hasPhysicalMapping, or with index-based cdif:PhysicalMapping items.

## DataCatalog

[^ Back to TOC](#table-of-contents)

An accessible collection of data. The data might be metadata (about other resources) or datasets.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include 'DataCatalog'|
|`@id`|Optional|string.uri|
|`schema:name`|Optional|string|
|`schema:url`|Optional|string.url|
|`schema:identifier`|Optional|string.uri or [PropertyValue-(identifier)](#propertyvalue-identifier)|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include 'DataCatalog'

### @id

* **Cardinality:** Optional
* **Content:** string.uri
* **Description:** identifier for graph node.

### schema:name

* **Cardinality:** Optional
* **Content:** string
* **Description:** Label for the data catalogue.

### schema:url

* **Cardinality:** Optional
* **Content:** string.url
* **Description:** Web Location of a page describing the resource (landing page), might provide links or instructions to get resource content; analogous to dcat:landingPage.

### schema:identifier

* **Cardinality:** Optional
* **Content:** string.uri or [PropertyValue-(identifier)](#propertyvalue-identifier)
* **Description:** Identifier for the data catalogue.

## Dataset/dcat:CatalogRecord

[^ Back to TOC](#table-of-contents)

This is the class used to provide information about the metadata record itself.

|property|cardinality|content|
|-|-|-|
|`@id`|**Required**|string.uri|
|`@type`|**Required**, Repeatable|string.uri; the list must include "Dataset"|
|`schema:additionalType`|**Required**, Repeatable|string|
|`schema:about`|**Required**|[object reference](#object-reference)|
|`dcterms:conformsTo`|**Required**, Repeatable|object reference|
|`schema:description`|Optional|string|
|`schema:maintainer`|Optional|[Person](#person) or [Organization](#organization)|
|`schema:sdDatePublished`|Optional|ISO 8601 formatted date/datetime|
|`schema:includedInDataCatalog`|Optional|[DataCatalog](#datacatalog)|

### @id

* **Cardinality:** Required
* **Content:** string.uri
* **Description:** Identifier for the metadata record.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include "Dataset"

### schema:additionalType

* **Cardinality:** Required, Repeatable
* **Content:** string
* **Description:** The subjectOf/Dataset with information about the metadata record must have an additional type `dcat:CatalogRecord` declared, to distinguish it from other possible schema:subjectOf or schema:Dataset instances.

### schema:about

* **Cardinality:** Required
* **Content:** [object reference](#object-reference)
* **Description:** This must be a reference to the metadata record that this node documents, using the \@id of that record.

### dcterms:conformsTo

* **Cardinality:** Required, Repeatable
* **Content:** object reference
* **Description:** Identifiers for conformance classes/profiles that the metadata record follows. A CDIF data description record is validated against this composite (cdifCore + cdifDiscovery + cdifDataDescription), so it must include \"https://w3id.org/cdif/core/2.0\" and \"https://w3id.org/cdif/discovery/2.0\". schema:variableMeasured is required. It may be empty only in a record that does not declare data description conformance, since a record that declares it lists at least one variable; a record whose schema:variableMeasured is non-empty must also include \"https://w3id.org/cdif/data_description/2.0\", and each variable must be typed cdi:InstanceVariable.

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** other information about the metadata record that might be useful.

### schema:maintainer

* **Cardinality:** Optional
* **Content:** [Person](#person) or [Organization](#organization)
* **Description:** Identification of the agent that maintains the metadata, with contact information. Should include person name and affiliation, or position name and affiliation, or just organisation name. e-mail address is preferred contact information.

### schema:sdDatePublished

* **Cardinality:** Optional
* **Content:** ISO 8601 formatted date/datetime
* **Description:** date of most recent update to the metadata content

### schema:includedInDataCatalog

* **Cardinality:** Optional
* **Content:** [DataCatalog](#datacatalog)
* **Description:** identify the source for the origin the metadata record

## Defined Term

[^ Back to TOC](#table-of-contents)

A term from a controlled vocabulary.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include 'DefinedTerm'|
|`schema:name`|Required if no identifier or termCode|string|
|`schema:identifier`|Required if no name or termCode|string.uri or [PropertyValue-(identifier)](#propertyvalue-identifier)|
|`schema:termCode`|Required if no name or identifier|string|
|`schema:inDefinedTermSet`|Optional|string or [object reference](#object-reference)|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include 'DefinedTerm'

### schema:name

* **Cardinality:** Required if no identifier or termCode
* **Content:** string
* **Description:** label for the term

### schema:identifier

* **Cardinality:** Required if no name or termCode
* **Content:** string.uri or [PropertyValue-(identifier)](#propertyvalue-identifier)
* **Description:** an identifier string or PropertyValue object specifying the identifier for a term

### schema:termCode

* **Cardinality:** Required if no name or identifier
* **Content:** string
* **Description:** A representative code for this keyword in the controlled vocabulary. Analogous to skos:Notation

### schema:inDefinedTermSet

* **Cardinality:** Optional
* **Content:** string or [object reference](#object-reference)
* **Description:** Name for the controlled vocabulary responsible for this keyword.

## dqv:QualityMeasurement

[^ Back to TOC](#table-of-contents)

A quality measurement reported for the resource; an item of `dqv:hasQualityMeasurement`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include 'dqv:QualityMeasurement'|
|`dqv:isMeasurementOf`|**Required**|string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|
|`dqv:value`|**Required**|string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include 'dqv:QualityMeasurement'

### dqv:isMeasurementOf

* **Cardinality:** Required
* **Content:** string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** specifies the quality measure type whose value is specified in this QualityMeasurement. A quality measurement names one measure, the one its `dqv:value` reports.

### dqv:value

* **Cardinality:** Required
* **Content:** string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** specifies the value of the measure specified Use a `schema:DefinedTerm` for a result taken from a vocabulary.

## EntryPoint

[^ Back to TOC](#table-of-contents)

Use to document the URL that is the target for invoking an action, or that is the target object of a link relationship. The two uses have different shapes: the target of an [Action](#action) is a URL template for a service request, and the target of a [LinkRole](#linkrole) is a plain URL with a label and format, or a name alone when the target has no web address.

|property|cardinality|content|
|-|-|-|
|`schema:urlTemplate`|**Required**|string|
|`@type`|**Required**, Repeatable|string. Uri; the list must include "EntryPoint"|
|`schema:httpMethod`|Optional, Repeatable|string, one of GET, PUT, POST, PATCH, DELETE, COPY, HEAD, OPTIONS, PROPFIND|
|`schema:contentType`|Optional, Repeatable|string, MIME Type|
|`schema:description`|Optional|string|
|`schema:encodingFormat`|Optional, Repeatable|array of string (MIME type)|
|`schema:name`|Optional|string|
|`schema:url`|Optional (recommended)|string.url|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string. Uri; the list must include "EntryPoint"

Properties for the target of an [Action](#action):

### schema:urlTemplate

* **Cardinality:** Required
* **Content:** string
* **Description:** A templated URL; parameters are enclosed in curly braces ({..}) and must be documented in the query-input of the Action. The template should be consistent with URI Template (https://datatracker.ietf.org/doc/html/rfc6570).

### schema:httpMethod

* **Cardinality:** Optional, Repeatable
* **Content:** string, one of GET, PUT, POST, PATCH, DELETE, COPY, HEAD, OPTIONS, PROPFIND
* **Description:** HTTP method for the request; only applicable if the protocol is http or a protocol that tunnels on http.

### schema:contentType

* **Cardinality:** Optional, Repeatable
* **Content:** string, MIME Type
* **Description:** The supported content type(s) for responses from the service endpoint.

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** Text description of the request target.

Properties for the target of a [LinkRole](#linkrole). The target gives a `schema:url`, a `schema:name`, or both:

### schema:encodingFormat

* **Cardinality:** Optional, Repeatable
* **Content:** string**,** MIME TYPE**
* **Description:** MIME type / media type identifier for the representation of a linked object.

### schema:name

* **Cardinality:** Optional
* **Content:** string
* **Description:** Label for the resource located by the URL. Required, and not empty, when the target of a LinkRole gives no `schema:url`: a target known only by a description, such as a cited work with no web address, carries the name alone.

### schema:url

* **Cardinality:** Optional (recommended)
* **Content:** string.url
* **Description:** Locator that can be used to retrieve the target resource on the Web. The target of a LinkRole gives this, a `schema:name`, or both.

## GeoCoordinates

[^ Back to TOC](#table-of-contents)

A point location specified with latitude and longitude in decimal degrees, using the WGS84 spatial reference system.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string:uri; the list must include 'GeoCoordinates'|
|`schema:latitude`|**Required**|number|
|`schema:longitude`|**Required**|number|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; the list must include 'GeoCoordinates'

### schema:latitude

* **Cardinality:** Required
* **Content:** number
* **Description:** Decimal degrees, value \>=-90 and \<= 90.

### schema:longitude

* **Cardinality:** Required
* **Content:** number
* **Description:** east-longitude coordinate in decimal degrees. Value must be \>= -180 and \<= 180

## GeoShape

[^ Back to TOC](#table-of-contents)

CDIF limits schema:GeoShape to a box or line (schema.org includes other options). Point locations are tuples of {latitude east-longitude} (y x). (documentation from [Science on Schema.org](https://github.com/ESIPFed/science-on-schema.org/blob/develop/guides/Dataset.md#spatial-coverage) see details there)

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string:uri; the list must include 'GeoShape'|
|`schema:box`|Required if no line|string|
|`schema:line`|Required if no box|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; the list must include 'GeoShape'

### schema:box

* **Cardinality:** Required if no line
* **Content:** string
* **Description:** A rectangular (in lat-long space) extent specified by two points, the first in the lower left (southwest) corner and the second in the upper right (northeast) corner. The schema.org [GeoShape](https://schema.org/GeoShape) documentation states *Either whitespace or commas can be used to separate latitude and longitude; whitespace should be used when writing a list of several such points*.\" Since the box is a list of points, a space should be used to separate the latitude and longitude values. The two corner coordinate points are separated by a space. \'East longitude\' means positive longitude values are east of the prime (Greenwich) meridian.

### schema:line

* **Cardinality:** Required if no box
* **Content:** string
* **Description:** a series of two or more points. Use for extents like a ship track, flight path, or foot traverse.

## Labeled Link

[^ Back to TOC](#table-of-contents)

A work at a URL, such as a licence or a policy document.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include 'CreativeWork'|
|`schema:url`|**Required**|string:uri|
|`schema:name`|Optional|string|
|`schema:description`|Optional|string|
|`dcat:hadRole`|Optional|dcat:Role node, string, [object reference](#object-reference), [DefinedTerm](#defined-term) or skos:Concept|
|`dcterms:relation`|Optional|[object reference](#object-reference) (recommended) or string.uri|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include 'CreativeWork'

### schema:url

* **Cardinality:** Required
* **Content:** string:uri
* **Description:** URL for web location to GET the resource

### schema:name

* **Cardinality:** Optional
* **Content:** string
* **Description:** Label for the linked resource

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** Text description of the linked resource.

### dcat:hadRole

* **Cardinality:** Optional
* **Content:** dcat:Role node, string, [object reference](#object-reference), [DefinedTerm](#defined-term) or skos:Concept
* **Description:** Role of the related resource, for a link that expresses a typed relationship; a plain labelled link such as a licence omits it.

### dcterms:relation

* **Cardinality:** Optional
* **Content:** [object reference](#object-reference) (recommended) or string.uri
* **Description:** The related resource, as distinct from schema:url, the presentation URL of the link itself.

## LinkRole

[^ Back to TOC](#table-of-contents)

This is the type used for links that have an associated semantic conveyed by the linkRelationship.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include 'LinkRole'|
|`schema:linkRelationship`|**Required**|string or [DefinedTerm](#defined-term)|
|`schema:target`|**Required**|[EntryPoint](#entrypoint), with `schema:url` or `schema:name`|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include 'LinkRole'

### schema:linkRelationship

* **Cardinality:** Required
* **Content:** string or [DefinedTerm](#defined-term)
* **Description:** Term that specifies the relationship between the source and target of the link.

### schema:target

* **Cardinality:** Required
* **Content:** [EntryPoint](#entrypoint), with `schema:url` or `schema:name`
* **Description:** The link target: its URL, along with a label and encoding format for the target resource. The target is typed `schema:EntryPoint` and must give a `schema:url`, a non-empty `schema:name`, or both. A name alone is for a target with no web address, such as a cited work known only by its bibliographic description.

## MonetaryGrant

[^ Back to TOC](#table-of-contents)

A source of funding for the described resource; an item of `funding`.

|property|cardinality|content|
|-|-|-|
|`schema:identifier`|Required if no name or funder|string.uri or [PropertyValue-(identifier)](#propertyvalue-identifier)|
|`schema:name`|Required if no identifier or funder|string|
|`schema:funder`|Required if no identifier or name|[object reference](#object-reference), [Person](#person), or [Organization](#organization)|
|`@type`|**Required**, Repeatable|string.uri; the list must include 'MonetaryGrant'|
|`schema:description`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include 'MonetaryGrant'

- **CHOICE (at least one of identifier, name, or funder**

### schema:identifier

* **Cardinality:** Required if no name or funder
* **Content:** string.uri or [PropertyValue-(identifier)](#propertyvalue-identifier)
* **Description:** identifier for a particular grant

### schema:name

* **Cardinality:** Required if no identifier or funder
* **Content:** string
* **Description:** title of the grant

### schema:funder

* **Cardinality:** Required if no identifier or name
* **Content:** [object reference](#object-reference), [Person](#person), or [Organization](#organization)
* **Description:** the person or organisation that sponsors or grants the acknowledged funding.

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** description of the funding or grant

## Organization

[^ Back to TOC](#table-of-contents)

An organisation acting as an agent.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri|
|`schema:name`|Required if no identifier|string|
|`schema:identifier`|Required if no name|string.uri or [PropertyValue-(identifier)](#propertyvalue-identifier)|
|`@id`|Optional|string.uri|
|`schema:additionalType`|Optional, Repeatable|string, [object reference](#object-reference), [DefinedTerm](#defined-term) or skos:Concept (an inline concept needs an `@id`); URI-shaped values must be `{"@id": "..."}` (see [URI-shape values](#uri-shape-values-in-propertyid-and-additionaltype))|
|`schema:alternateName`|Optional, Repeatable|array of string|
|`schema:description`|Optional|string|
|`schema:sameAs`|Optional, Repeatable|string, [object reference](#object-reference)|

### @id

* **Cardinality:** Optional
* **Content:** string.uri
* **Description:** Identifier for this graph node. Useful to reference this Organization using object references if they appear more that once in the metadata record.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri
* **Description:** rdf:type; the list must include schema:Organization. Other types may be added beside it for more precision, for example schema:FundingAgency, schema:Consortium or schema:ResearchOrganization; the kind of organization may be given in schema:additionalType instead.

### schema:name

* **Cardinality:** Required if no identifier
* **Content:** string
* **Description:** Label for the Organization

### schema:identifier

* **Cardinality:** Required if no name
* **Content:** string.uri or [PropertyValue-(identifier)](#propertyvalue-identifier)
* **Description:** identifier for organisation

### schema:additionalType

* **Cardinality:** Optional, Repeatable
* **Content:** string, [object reference](#object-reference), [DefinedTerm](#defined-term) or skos:Concept (an inline concept needs an `@id`); URI-shaped values must be `{"@id": "..."}` (see [URI-shape values](#uri-shape-values-in-propertyid-and-additionaltype))
* **Description:** other type names or identifiers to classify an organisation in more detail

### schema:alternateName

* **Cardinality:** Optional, Repeatable
* **Content:** array of string
* **Description:** other labels by which the organisation might be known

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** Free text description providing additional information about an organisation

### schema:sameAs

* **Cardinality:** Optional, Repeatable
* **Content:** string, [object reference](#object-reference)
* **Description:** other identifiers for the organisation

## Person

[^ Back to TOC](#table-of-contents)

Object representing a person.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include 'Person'|
|`schema:name`|Required if no identifier|string|
|`schema:identifier`|Required if no name|string.uri or [PropertyValue-(identifier)](#propertyvalue-identifier)|
|`@id`|Optional|string.uri|
|`schema:description`|Optional|string|
|`schema:alternateName`|Optional, Repeatable|array of string|
|`schema:affiliation`|Optional, Repeatable|[Organization](#organization), or an array of [Organization](#organization)|
|`schema:contactPoint`|Optional|[ContactPoint](#contactpoint)|
|`schema:sameAs`|Optional, Repeatable|string, [object reference](#object-reference)|

### @id

* **Cardinality:** Optional
* **Content:** string.uri
* **Description:** Identifier for this graph node. Useful to reference this Person using object references if they appear more that once in the metadata record.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include 'Person'
* **Description:** rdf:type for this JSON-LD object.

### schema:name

* **Cardinality:** Required if no identifier
* **Content:** string
* **Description:** Label for person that is meaningful for human users, should format consistently. Recommend \'Family Name, Given Name\' format.

### schema:identifier

* **Cardinality:** Required if no name
* **Content:** string.uri or [PropertyValue-(identifier)](#propertyvalue-identifier)
* **Description:** identifier for person, recommend ORCID

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** Other useful information about the person.

### schema:alternateName

* **Cardinality:** Optional, Repeatable
* **Content:** array of string
* **Description:** Other names by which the person is known.

### schema:affiliation

* **Cardinality:** Optional, Repeatable
* **Content:** [Organization](#organization), or an array of [Organization](#organization)
* **Description:** Organization, or organizations, that the person is associated with.

### schema:contactPoint

* **Cardinality:** Optional
* **Content:** [ContactPoint](#contactpoint)
* **Description:** A contact point must give an email or a schema:url. Schema.org allows telephone and postal contacts as well.

### schema:sameAs

* **Cardinality:** Optional, Repeatable
* **Content:** string, [object reference](#object-reference)
* **Description:** other identifiers for the person

## Place

[^ Back to TOC](#table-of-contents)

A named or geolocated place; the value of `spatialCoverage`. At least one of name, identifier, geo, or geosparql:hasGeometry is required. `alternateName` and `additionalType` may also be given.

|property|cardinality|content|
|-|-|-|
|`schema:name`|Required if no identifier, geo, or geosparql:hasGeometry|string or [DefinedTerm](#defined-term)|
|`schema:identifier`|Required if no name, geo, or geosparql:hasGeometry|string or [PropertyValue-(identifier)](#propertyvalue-identifier)|
|`schema:geo`|Required if no name, identifier, or geosparql:hasGeometry|[GeoCoordinates](#geocoordinates) or [GeoShape](#geoshape)|
|`geosparql:hasGeometry`|Required if no name, identifier, or geo|[sf:SimpleFeature](#sfsimplefeature)|
|`@type`|**Required**, Repeatable|string:uri; the list must include "schema:Place"|
|`schema:additionalType`|Optional, Repeatable|string or [DefinedTerm](#defined-term)|
|`schema:alternateName`|Optional, Repeatable|array of string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; the list must include "schema:Place"

CHOICE. At least one of the following four is required

### schema:additionalType

* **Cardinality:** Optional, Repeatable
* **Content:** string or [DefinedTerm](#defined-term)
* **Description:** Domain-specific type classifications for this place (e.g. facility type, laboratory classification, feature type)

### schema:name

* **Cardinality:** Required if no identifier, geo, or geosparql:hasGeometry
* **Content:** string or [DefinedTerm](#defined-term)
* **Description:** A place name for the location, either as a string or a DefinedTerm from a gazetteer.

### schema:identifier

* **Cardinality:** Required if no name, geo, or geosparql:hasGeometry
* **Content:** string or [PropertyValue-(identifier)](#propertyvalue-identifier)
* **Description:** a string or PropertyValue object that specifies an identifier, ideally a resolvable URI for the place that is the subject of the described resource.

### schema:geo

* **Cardinality:** Required if no name, identifier, or geosparql:hasGeometry
* **Content:** [GeoCoordinates](#geocoordinates) or [GeoShape](#geoshape)
* **Description:** Either a bounding box or a point location. Use WGS 84 latitude and longitude coordinates

### geosparql:hasGeometry

* **Cardinality:** Required if no name, identifier, or geo
* **Content:** [sf:SimpleFeature](#sfsimplefeature)
* **Description:** A single geometry object (not an array). Optional geographic extent using [wkt geometry](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry), see [Ocean InfoHub](https://book.oceaninfohub.org/thematics/spatial/README.html#simple-geosparql-wkt). Other geometry schemes might be specified in a specific domain profile, e.g. for atmospheric, subsurface data, or local coordinate systems. NOTE that the location specified here should be the same as the schema.org point or contained within the specified bounding box.

### schema:alternateName

* **Cardinality:** Optional, Repeatable
* **Content:** array of string
* **Description:** multiple place names or [DefinedTerm](#defined-term)s that have a place name and URI for the location

## PropertyValue-(identifier)

[^ Back to TOC](#table-of-contents)

A structured identifier; a value of `identifier`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include 'PropertyValue'|
|`schema:value`|Required if no url|string|
|`schema:url`|Required if no value|string.url|
|`schema:propertyID`|Optional|string or [object reference](#object-reference); URI-shaped values must be `{"@id": "..."}` (see [URI-shape values](#uri-shape-values-in-propertyid-and-additionaltype))|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include 'PropertyValue'

### schema:value

* **Cardinality:** Required if no url
* **Content:** string
* **Description:** the identifier string. E.g. 10.5066/F7VX0DMQ

### schema:url

* **Cardinality:** Required if no value
* **Content:** string.url
* **Description:** web-resolvable string for the identifier; host name part is location of a resolver that will return some representation for the given identifier value. E.g. https://doi.org/10.5066/F7VX0DMQ

### schema:propertyID

* **Cardinality:** Optional
* **Content:** string or [object reference](#object-reference); URI-shaped values must be `{"@id": "..."}` (see [URI-shape values](#uri-shape-values-in-propertyid-and-additionaltype))
* **Description:** In this context for the schema:PropertyValue, this field is an identifier for the identifier schema, e.g. DOI, ARK. Get values from https://registry.identifiers.org/registry/ for interoperability

## PropertyValue-(variableMeasured)

[^ Back to TOC](#table-of-contents)

The schema.org base properties of a `variableMeasured` item.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include "PropertyValue" or "PropertyValueSpecification"|
|`schema:name`|**Required**|string|
|`@id`|Optional|string.uri|
|`schema:description`|Optional|string|
|`schema:alternateName`|Optional, Repeatable|array of string|
|`schema:measurementTechnique`|Optional|string, [object reference](#object-reference), or [DefinedTerm](#defined-term)|
|`schema:propertyID`|Optional, Repeatable|string, [object reference](#object-reference), or [DefinedTerm](#defined-term)|
|`schema:unitText`|Optional|string|
|`schema:unitCode`|Optional|string or [DefinedTerm](#defined-term)|
|`schema:minValue`|Optional|number|
|`schema:maxValue`|Optional|number|
|`schema:url`|Optional|string or [LabeledLink](#labeled-link)|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include "PropertyValue" or "PropertyValueSpecification"

### @id

* **Cardinality:** Optional
* **Content:** string.uri

### schema:name

* **Cardinality:** Required
* **Content:** string
* **Description:** string label associated with the variable in the dataset serialisation

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** description of variable intention and implementation.

### schema:alternateName

* **Cardinality:** Optional, Repeatable
* **Content:** array of string
* **Description:** human intelligible name for variable that conveys semantics

### schema:measurementTechnique

* **Cardinality:** Optional
* **Content:** string, [object reference](#object-reference), or [DefinedTerm](#defined-term)
* **Description:** Text description or URI specifying how values for the variable were obtained.

### schema:propertyID

* **Cardinality:** Optional, Repeatable
* **Content:** string, [object reference](#object-reference), or [DefinedTerm](#defined-term)
* **Description:** identifier or name for the property concept

### schema:unitText

* **Cardinality:** Optional
* **Content:** string
* **Description:** unit of measurement as text

### schema:unitCode

* **Cardinality:** Optional
* **Content:** string or [DefinedTerm](#defined-term)
* **Description:** URI or code identifying the unit of measure

### schema:minValue

* **Cardinality:** Optional
* **Content:** number
* **Description:** minimum numeric value for this variable in the dataset

### schema:maxValue

* **Cardinality:** Optional
* **Content:** number
* **Description:** maximum numeric value for this variable in the dataset

### schema:url

* **Cardinality:** Optional
* **Content:** string or [LabeledLink](#labeled-link)
* **Description:** references additional information, and label could be used to indicate type of description -- e.g., I-ADOPT, CDIF, etc.

## PropertyValueSpecification

[^ Back to TOC](#table-of-contents)

Description of the kind of value expected for a parameter value.

|property|cardinality|content|
|-|-|-|
|`schema:valueName`|**Required**|string|
|`schema:description`|**Required**|string|
|`@type`|**Required**, Repeatable|string.uri; the list must include 'schema:PropertyValueSpecification'|
|`schema:valueRequired`|Optional|boolean|
|`schema:valuePattern`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include 'schema:PropertyValueSpecification'

### schema:valueName

* **Cardinality:** Required
* **Content:** string
* **Description:** This will be used to match the specification to parameters in a template string used to construct a query.

### schema:description

* **Cardinality:** Required
* **Content:** string
* **Description:** Explanation of the purpose of the parameter, its range of values, datatype, etc.

### schema:valueRequired

* **Cardinality:** Optional
* **Content:** boolean
* **Description:** Default is true. False if the specified parameter is not required to fill the template.

### schema:valuePattern

* **Cardinality:** Optional
* **Content:** string
* **Description:** regular expression to validate values for template parameters.

## sf:SimpleFeature

[^ Back to TOC](#table-of-contents)

The value of a [Place](#place)'s `geosparql:hasGeometry`: a single object (not an array), optional on the Place.

|property|cardinality|content|
|-|-|-|
|`geosparql:asWKT`|**Required**, Repeatable|array of one or more typed strings, each {\"@type\": \"geosparql:wktLiteral\", \"@value\": string}|
|`@type`|**Required**|array holding exactly one `sf:` geometry type|

### @type

* **Cardinality:** Required
* **Content:** array holding one string
* **Description:** an array holding exactly one of sf:Point, sf:LineString, sf:Polygon, sf:MultiPoint, sf:MultiLineString, sf:MultiPolygon or sf:GeometryCollection (sf: is http://www.opengis.net/ont/sf#). The JSON Schema rejects a geometry without it or with any other type; SHACL reports a Warning. See https://opengeospatial.github.io/ogc-geosparql/geosparql11/sf_geometries.ttl

### geosparql:asWKT

* **Cardinality:** Required, Repeatable
* **Content:** array of one or more typed strings, each {\"@type\": \"geosparql:wktLiteral\", \"@value\": string}
* **Description:** geosparql specifies that a well known text (WKT) geometry object has an \@value that is a WKT string (e.g. \'POINT(-76 -18)\'), and an \@type \"geosparql:wktLiteral\". Give \@type as a single string; the array form is deprecated (invalid JSON-LD). The coordinate reference system is CRS84 (longitude then latitude) unless the string starts with another CRS IRI in angle brackets, e.g. `<http://www.opengis.net/def/crs/EPSG/0/4326> POINT(-18 -76)`. The value is an array, even for one string; repeat it to give the same geometry in more than one coordinate reference system.

## spdx:Checksum

[^ Back to TOC](#table-of-contents)

A checksum of a downloadable file; the value of `spdx:checksum`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include 'spdx:Checksum'|
|`spdx:algorithm`|**Required**|string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|
|`spdx:checksumValue`|**Required**|string of hexadecimal digits|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include 'spdx:Checksum'

### spdx:algorithm

* **Cardinality:** Required
* **Content:** string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** Name or identifier for the algorithm used to calculate the checksum.

### spdx: checksumValue

* **Cardinality:** Required
* **Content:** string of hexadecimal digits
* **Description:** the checksum, written as hexadecimal digits (`0-9`, `a-f`, `A-F`).

## time:Instant

[^ Back to TOC](#table-of-contents)

A bound of a [time:ProperInterval](#timeproper-interval), located either by a numeric position in a temporal reference system or by a calendar date. In an interval bounded only by instants, both bounds use the same form; beside a named era, each bound may be either.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string:uri; the list must include 'time:Instant'|
|`time:inTimePosition`|Choice-one of time:inTimePosition, time:inXSDDate is required|[time:TimePosition](#timetimeposition)|
|`time:inXSDDate`|Choice-one of time:inTimePosition, time:inXSDDate is required|string (xsd:date, YYYY-MM-DD)|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; the list must include 'time:Instant'

Choice:

### time:inTimePosition

* **Cardinality:** Choice-one of time:inTimePosition, time:inXSDDate is required
* **Content:** [time:TimePosition](#timetimeposition)
* **Description:** numeric position of the instant in a temporal reference system, for intervals with numeric age bounds

OR:

### time:inXSDDate

* **Cardinality:** Choice-one of time:inTimePosition, time:inXSDDate is required
* **Content:** string (xsd:date, YYYY-MM-DD)
* **Description:** calendar date of the instant, as an xsd:date (YYYY-MM-DD, optionally with a time zone offset), for intervals with calendar date bounds

## time:Proper Interval

[^ Back to TOC](#table-of-contents)

Intervals can be bounded by named ordinal eras (e.g. Jurassic, Tang dynasty, Palaeolithic) identified by URI, by numeric bounds that are time coordinates in a specified reference system (a time:Instant located by the TimePosition data type), or by calendar dates (a time:Instant located by an xsd:date). The calendar-date form is the object alternative to an ISO 8601 interval string, for when the interval needs a description. This implementation is a simplified profile based on the [W3C OWL time specification](https://www.w3.org/TR/owl-time/), using the [http://www.w3.org/2006/time#](http://www.w3.org/2006/time) namespace, which is included in the default context for this profile.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string:uri; the list must include 'time:ProperInterval'|
|`time:intervalStartedBy`|Choice-at least one of time:intervalFinishedBy, time:intervalStartedBy is required|[object reference](#object-reference) to a named era, e.g. `{"@id": "isc:LowerDevonian"}`|
|`time:intervalFinishedBy`|Choice-at least one of time:intervalFinishedBy, time:intervalStartedBy is required|[object reference](#object-reference) to a named era, e.g. `{"@id": "isc:LowerDevonian"}`|
|`time:hasBeginning`|Choice-at least one of time:hasBeginning, time:hasEnd is required|[time:Instant](#timeinstant)|
|`time:hasEnd`|Choice-at least one of time:hasBeginning, time:hasEnd is required|[time:Instant](#timeinstant)|
|`schema:description`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; the list must include 'time:ProperInterval'

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** Text description of the time interval. If defined by an ISO8601 time interval string, put that here.

Choice:

### time:intervalStartedBy

* **Cardinality:** Choice-at least one of time:intervalFinishedBy, time:intervalStartedBy is required
* **Content:** [object reference](#object-reference) to a named era, e.g. `{"@id": "isc:LowerDevonian"}`
* **Description:** identifier for a named time ordinal era that is older bound of time interval, e.g. \'isc:LowerDevonian\'

### time:intervalFinishedBy

* **Cardinality:** Choice-at least one of time:intervalFinishedBy, time:intervalStartedBy is required
* **Content:** [object reference](#object-reference) to a named era, e.g. `{"@id": "isc:LowerDevonian"}`
* **Description:** identifier for a named time ordinal era that is younger bound of time interval, e.g. \'isc:LowerDevonian\'

OR:

### time:hasBeginning

* **Cardinality:** Choice-at least one of time:hasBeginning, time:hasEnd is required
* **Content:** [time:Instant](#timeinstant)
* **Description:** Temporal position for the beginning (older bound) of the interval, located by a numeric value in a temporal reference system or by a calendar date

### time:hasEnd

* **Cardinality:** Choice-at least one of time:hasBeginning, time:hasEnd is required
* **Content:** [time:Instant](#timeinstant)
* **Description:** Temporal position for the end (younger bound) of the interval, located by a numeric value in a temporal reference system or by a calendar date

## time:TimePosition

[^ Back to TOC](#table-of-contents)

A numeric position in a temporal reference system; the value of `time:inTimePosition`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string:uri; the list must include 'time:TimePosition'|
|`time:hasTRS`|**Required**|string.uri or [object reference](#object-reference)|
|`time:numericPosition`|**Required**|number|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string:uri; the list must include 'time:TimePosition'

### time:hasTRS

* **Cardinality:** Required
* **Content:** string.uri or [object reference](#object-reference)
* **Description:** identifier for a temporal reference system; default is million years before present as a decimal number. Default is http://www.opengis.net/def/crs/OGC/0/ChronometricGeologicTime

### time:numericPosition

* **Cardinality:** Required
* **Content:** number
* **Description:** Number that locates a temporal position in the reference frame defined by the hasTRS property.

## Web API

[^ Back to TOC](#table-of-contents)

Provides information to request data through a web accessible service endpoint. This implementation uses the schema.org Action to document url or url template and parameters. At this point, schema is set up for one action\-- an HTTP Get that requests data. The url template parameters (in curly brackets \'{}\') specify query parameters to filter the source data, request particular output formats or other options offered by the interface.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri|
|`schema:serviceType`|**Required**, Repeatable|array of: string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept|
|`schema:termsOfService`|**Required**, Repeatable|array of string, [object reference](#object-reference) or [LabeledLink](#labeled-link), at least one|
|`schema:potentialAction`|**Required**, Repeatable|[Action](#action)|
|`schema:documentation`|Optional|string or [LabeledLink](#labeled-link)|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri
* **Description:** rdf:type; the list must contain schema:WebAPI.

### schema:serviceType

* **Cardinality:** Required, Repeatable
* **Content:** array of: string, [object reference](#object-reference), [DefinedTerm](#defined-term), or skos:Concept
* **Description:** Specify the kind of service. Ideally this should be a resolvable identifier. Currently there is no widely adopted registry for serviceType identifiers. Services might be defined at different levels of granularity, and classifications might focus on function, data formats, thematic content, security, or other aspects of the service definition. For interoperability, there must be an external arrangement between data providers and consumers on the strings that will be used to specify service types.

### schema:termsOfService

* **Cardinality:** Required, Repeatable
* **Content:** array of string, [object reference](#object-reference) or [LabeledLink](#labeled-link), at least one
* **Description:** Description of access privileges required to use the API, e.g. registration, licensing, payments. Note that access constraints applying to all distributions of the resource should be specified in the access constraints for the resource description as a whole.

### schema:documentation

* **Cardinality:** Optional
* **Content:** string or [LabeledLink](#labeled-link)
* **Description:** A machine-actionable description of a service instance. Examples include OpenAPI documents, OGC Capabilities documents. Software designed to utilise a particular service type will typically include functionality to parse such a description document and engage with the service endpoint. If such a document is available for the service instance providing the resource distribution, it should be included in the distribution metadata.

### schema:potentialAction

* **Cardinality:** Required, Repeatable
* **Content:** [Action](#action)
* **Description:** Description of the operations offered by the interface.

# Value types

<a id="data-types-added-by-cdif-data-description-profile"></a>
<a id="data-types-added-by-cdif-discovery-profile"></a>
<a id="data-types-used-for-cdif-core"></a>

[^ Back to TOC](#table-of-contents)

Structures used as property values that are not classes in their own right.

## Object reference

[^ Back to TOC](#table-of-contents)

Linked data is implemented in rdf using URIs to reference objects that might be located in other parts of a graph, or remotely and accessed online. In the JSON-LD implementation, simply using a URI string as the value of a property does not create such a link---the value is simply a string, not the object reference by the URI. An \"object ref\" is always a string containing the id of the referenced object. Thus

*\"schema:funder\": \"<https://ror.org/021nxhr62>\"*

Does not create a link. Object references are implemented in JSON-LD as object that have a single node identifier as it property.

*\"schema:funder\": { \"@id\": \"https://ror.org/021nxhr62\" }*

Is the correct syntax to implement an object reference. Throughout this document, if \'object reference\' is included as a value type for a property, be aware that instance documents might simply have this kind of object as the property value.

## cdifConceptOrTerm

[^ Back to TOC](#table-of-contents)

A SKOS Concept in JSON-LD form: a unit of thought within a concept scheme. Used throughout the CDIF Data Description profile as the value type for controlled-vocabulary references (data types, units, roles, value domains, etc.). As a property value type, cdifConceptOrTerm is an [object reference](#object-reference), a [DefinedTerm](#defined-term), or a skos:Concept as described here; a plain string is not permitted. Used by `cdif:describedUnitOfMeasure`; properties that also accept a plain string use [cdifConceptOrTermOrString](#cdifconceptortermorstring). 

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri|
|`skos:prefLabel`|**Required**|string, `LanguageTaggedValue`, or array|
|`skos:definition` / `skos:note`|Required for `skos:definition`; Optional for `skos:note` and the other note properties|string, `LanguageTaggedValue`, or array|
|`skos:inScheme` / `skos:topConceptOf`|Required, Repeatable for `skos:inScheme`; Optional, Repeatable for `skos:topConceptOf`|[object reference](#object-reference)|
|`@id`|Optional|string.uri|
|`skos:notation`|Optional|string|
|`skos:broader` / `skos:narrower`|Optional, Repeatable|Inline [skos:Concept](#cdifconceptorterm) or [object reference](#object-reference)|

### @id

* **Cardinality:** Optional
* **Content:** string.uri
* **Description:** URI identifier for this concept.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri
* **Description:** MUST include `skos:Concept`.

### skos:prefLabel

* **Cardinality:** Required
* **Content:** string, `LanguageTaggedValue`, or array
* **Description:** Preferred lexical label for this concept. A single string, a single language-tagged value, or an array of language-tagged values. Each language should appear at most once.

### skos:notation

* **Cardinality:** Optional
* **Content:** string
* **Description:** Classification code for this concept within a scheme.

### skos:definition / skos:note

* **Cardinality:** Required for `skos:definition`; Optional for `skos:note` and the other note properties
* **Content:** string, `LanguageTaggedValue`, or array
* **Description:** Documentary notes. `skos:definition` is a formal explanation of meaning; `scopeNote` clarifies intended use; `note` is general commentary; `example` illustrates usage. Additional `skos:historyNote`, `skos:changeNote`, and `skos:editorialNote` are also supported with the same content options.

### skos:inScheme / skos:topConceptOf

* **Cardinality:** Required, Repeatable for `skos:inScheme`; Optional, Repeatable for `skos:topConceptOf`
* **Content:** [object reference](#object-reference)
* **Description:** Concept scheme(s) this concept belongs to / is a top concept of.

### skos:broader / skos:narrower

* **Cardinality:** Optional, Repeatable
* **Content:** Inline [skos:Concept](#cdifconceptorterm) or [object reference](#object-reference)
* **Description:** Hierarchical relations (broader/narrower) and associative relations (related) to other concepts.

## cdifConceptOrTermOrString

[^ Back to TOC](#table-of-contents)

A data type that can be a plain string or a [cdifConceptOrTerm](#cdifconceptorterm) ([object reference](#object-reference), [DefinedTerm](#defined-term) or skos:Concept). The plain string is for legacy or single-word labels not yet bound to a vocabulary. Used by `cdif:usesConcept`, `cdif:function`, `cdif:platformType`, `cdif:physicalDataType` and `cdif:typeOfStatistic`.

## xsdDataType

[^ Back to TOC](#table-of-contents)

An enumeration of XML Schema datatype identifiers (xsd:* namespaced), used as a string value for [cdif:hasIntendedDataType](#cdiinstancevariable) on an InstanceVariable when the intended data type is a standard XSD primitive. Values:

`xsd:anyURI`, `xsd:base64Binary`, `xsd:boolean`, `xsd:byte`, `xsd:date`, `xsd:dateTime`, `xsd:decimal`, `xsd:double`, `xsd:float`, `xsd:gDay`, `xsd:gMonth`, `xsd:gMonthDay`, `xsd:gYear`, `xsd:gYearMonth`, `xsd:hexBinary`, `xsd:int`, `xsd:integer`, `xsd:language`, `xsd:long`, `xsd:Name`, `xsd:NCName`, `xsd:NMTOKEN`, `xsd:negativeInteger`, `xsd:nonNegativeInteger`, `xsd:nonPositiveInteger`, `xsd:normalizedString`, `xsd:positiveInteger`, `xsd:short`, `xsd:string`, `xsd:time`, `xsd:token`, `xsd:unsignedByte`, `xsd:unsignedInt`, `xsd:unsignedLong`, `xsd:unsignedShort`.

For non-XSD intended data types (e.g. domain-specific types defined in a controlled vocabulary), use a [DefinedTerm](#defined-term) or [skos:Concept](#cdifconceptorterm) instead.

# Namespaces

[^ Back to TOC](#table-of-contents)

- Namespace prefixes use in CDIF Discovery schema.org JSON-LD objects are specified by this JSON-LD context, which must be declared in every instance document. Note that the correct namespace URI for schema.org is '**http'**, not '**https'**. The [**https**://schema.org/](https://schema.org/) uri identifies the schema.org context document, not the namespace. This example context includes all the namespaces used in any cdif profile:

\"@context\": {\
\"schema\": \"http://schema.org/\",\
\"dcterms\": \"http://purl.org/dc/terms/\",\
\"geosparql\": \"http://www.opengis.net/ont/geosparql#\",\
\"spdx\": \"http://spdx.org/rdf/terms#\",\
\"cdi\": \"http://ddialliance.org/Specification/DDI-CDI/1.1/RDF/\",\
\"csvw\": \"http://www.w3.org/ns/csvw#\",\
\"prov\": \"http://www.w3.org/ns/prov#\",\
\"time\": \"http://www.w3.org/2006/time#\",\
\"dqv\": \"http://www.w3.org/ns/dqv#\",\
\"sf\": \"http://www.opengis.net/ont/sf#\",\
\"ex\": \"https://example.org/\",\
\"xsd\": \"http://www.w3.org/2001/XMLSchema#\",\
\"dcat\": \"http://www.w3.org/ns/dcat#\" }

# Notes on schema.org implementation

[^ Back to TOC](#table-of-contents)

## JSON-LD \@type

[^ Back to TOC](#table-of-contents)

JSON-LD every graph node has a \@type property that specifies the rdf:type for the node. This type has implications for the properties expected to be found in the content of the node, and should convey the intention of the kind of thing the node is intended to represent. In the CDIF JSON-LD implementation, most of the \@types are taken from the schema.org vocabulary, but there are a few exceptions for content items that do not map to the schema.org vocabulary. The \@type is always serialised as an array \[JSON list\] to allow for extensions that add additional typing.

## URI-shape values in `propertyID` and `additionalType`

[^ Back to TOC](#table-of-contents)

Building on the object-reference convention above, CDIF profiles set a JSON-LD semantic-clarity rule for two schema.org properties whose values often name external concepts: `schema:propertyID` and `schema:additionalType`. If the value's lexical form matches a URI or CURIE (`scheme:localname`, e.g. `wd:Q3099911`, `dcat:CatalogRecord`, `https://orcid.org/0000-...`), it MUST be serialised as an IRI reference — `{"@id": "..."}` — not as a bare string literal. A URI-shape string serialised as a literal does not participate in RDF entailment as a resource reference, which defeats the interoperability the URI was intended to provide.

Free-label strings (`"temperature"`, `"MaterialSample"`) remain valid as string values. `schema:DefinedTerm` objects also satisfy the rule.

This profile's SHACL rules (`dataDescriptionRules.shacl`) check this rule on every `schema:propertyID` and `schema:additionalType` value, and report a `sh:Violation` for a URI-shaped string literal. An object passes the check when it has an `@id` or is typed `schema:DefinedTerm`. An inline `skos:Concept` used as `schema:additionalType` therefore needs an `@id`; the JSON Schema requires it too.

Correct:

```json
"schema:additionalType": [
    { "@id": "dcat:CatalogRecord" },
    "material-sample"
],
"schema:propertyID": [
    { "@id": "https://qudt.org/vocab/quantitykind/Temperature" }
]
```

Incorrect (this profile's SHACL flags both strings):

```json
"schema:additionalType": ["dcat:CatalogRecord"],
"schema:propertyID": ["https://qudt.org/vocab/quantitykind/Temperature"]
```

## Repeating values

[^ Back to TOC](#table-of-contents)

Any property with a 1..\* or 0..\* cardinality has values that are always implemented as arrays. This makes client processing easier because tests for single or array values are not necessary. If a property is 'repeatable', then assume the implementation is an array (JSON list).

The self-contained [Codelist](https://github.com/Cross-Domain-Interoperability-Framework/profile-codelist) and [Concept Scheme](https://github.com/Cross-Domain-Interoperability-Framework/profile-conceptscheme) modules are an exception: they follow SKOS practice, in which some properties accept either a single value or an array, and which form each property takes is set per property, as stated in each profile's implementation guide.

## Namespace prefixes and JSON validation.

[^ Back to TOC](#table-of-contents)

Namespace prefixes are explicitly used in the example documents so that the JSON schema can validate instance documents. JSON Schema validates the literal JSON structure \-- property names, nesting, value types. Several features of JSON-LD can cause a semantically correct document to fail JSON Schema checks. The same property can appear as \"schema:name\", \"name\", or \"http://schema.org/name\" depending on the @context. A JSON Schema that checks for \"schema:name\" will reject a document that uses \"name\", even though both mean the same thing. See [Validating CDIF Profile Metadata](https://github.com/Cross-Domain-Interoperability-Framework/validation/blob/main/docs/CDIF-profiles-metadata-validation.md) for a detailed discussion of validation processes for CDIF metadata, and the use of framing to validate JSON-LD instances using different [JSON-LD forms](https://www.w3.org/TR/json-ld11/#forms-of-json-ld) or custom context documents..

## Use of dcat:CatalogRecord

[^ Back to TOC](#table-of-contents)

In a harvesting/federated catalogue system some metadata about the metadata is useful to keep track of where metadata came from, what format/profile it uses (harvesters need this to process), and update dates. Unambiguous expression of this information requires making statements about a metadata record distinct from the thing in the world that the metadata describes. In an RDF framework, this requires a distinct identifier for the metadata record object that will serve as the subject for these triples.

In the RDF serialisation, [Schema.org](http://schema.org/) metadata records are [JSON-LD node objects](https://www.w3.org/TR/json-ld/#node-objects), and include an \"@id\" keyword with a value that identifies the node, analogous to a primary key in a relational database. This identifier can be interpreted to represent a thing in the world that the metadata record (the \'node\') is about, or to represent the metadata record (a JSON object) itself.

To avoid this ambiguity, CDIF adopts the convention that the [schema.org](http://schema.org/) identifier property is used to identify a thing in the world that is the subject of the JSON-LD node. The identified thing might be physical, imaginary, abstract, or a digital object. The JSON-LD \@id property identifies a node in a graph, which is an abstract object. As a URI the \@id URI is expected to dereference to produce a JSON-LD object containing the properties that are attached to the graph node.

Given this convention, when the metadata record is processed, the processor should use the schema:identifier as subject of triples about the subject of the metadata record to avoid ambiguity. In addition, this convention would suggest that if a schema:identifier property is present, the \@id property should be interpreted to identify the JSON object that is the representation of the node in the knowledge graph. In practice JSON-LD processors use the \@id as the subject of triples generated from a JSON-LD object. A \'purist\' approach would require a level of indirection to assert that the \@id is about the thing identified by the schema:identifier. JSON-LD processors don\'t do this, so standard practice is to make the \@id the identifier for the described resource, requiring understanding that it identifies two things---the rdf object at that graph node, and the thing in the world described by the content of that node. This has worked for the most part because metadata providers have been quite lax in providing information about the provenance of the metadata node, and in particular the conformance criteria that were followed in generating the content of that node.

To address this issue, CDIF recommends that statements about the metadata record (the JSON object) as a distinct entity should be made using a separate identified node object. This node object is typed as a schema:Dataset, with additionalType [dcat:CatalogRecord](https://www.w3.org/TR/vocab-dcat-3/#Class:Catalog_Record) recognising that the DCAT v3 specification uses that element to address this precise issue. This node MUST be embedded in the Dataset metadata using the subjectOf property, the approach used in the accompanying JSON schema and examples, and is linked back to the dataset object via the \'about\' [object reference](#object-reference). A free standing catalogue record node linked to the dataset only by \'about\' is valid RDF, but fails the JSON Schema, which requires schema:subjectOf.

Example instance with dcat catalogue record content (mapped to schema.org properties). Only the catalogue record is complete here; a conforming record also carries what the composed modules require (see Conformance):

```json
{
  "@context": {
    "schema": "http://schema.org/",
    "dcterms": "http://purl.org/dc/terms/",
    "dcat": "http://www.w3.org/ns/dcat#",
    "prov": "http://www.w3.org/ns/prov#",
    "ex": "https://example.com/99152/"
  },
  "@id": "ex:URIforNode1",
  "@type": ["schema:Dataset"],
  "schema:identifier": "ex:URIforDescribedResource",
  "schema:name": "unique title for the resource",
  "schema:description": "Description of the resource",
  "schema:dateModified": "2017-05-23",
  "schema:license": ["https://creativecommons.org/licenses/by/4.0/"],
  "schema:url": "https://example.com/99152/landing-page",
  "schema:subjectOf": {
    "@id": "ex:URIforNode2",
    "@type": ["schema:Dataset"],
    "schema:additionalType": [{ "@id": "dcat:CatalogRecord" }],
    "schema:sdDatePublished": "2017-05-23",
    "schema:about": { "@id": "ex:URIforNode1" },
    "schema:description": "metadata about documentation for ex:URIforDescribedResource",
    "dcterms:conformsTo": [
      { "@id": "https://w3id.org/cdif/core/2.0" },
      { "@id": "https://w3id.org/cdif/discovery/2.0" },
      { "@id": "https://w3id.org/cdif/data_description/2.0" }
    ]
  }
}
```

A record conforming to several profiles lists every profile IRI in `dcterms:conformsTo`.

## Polymorphism of PropertyValue

[^ Back to TOC](#table-of-contents)

The schema.org PropertyValue type is used in several different contexts in the implementation of CDIF metadata. This is a result of how the expected values for some important properties are defined in schema.org. In the Discovery profile, PropertyValue is an allowed value type for variableMeasured and for identifier. In some more advanced profiles, PropertyValue is also an allowed value for additionalProperty.

The following table compared the properties and requirements for this schema.org type in these different contexts.

| Property | Description | identifier | variableMeasured | additionalProperty |
|---|---|---|---|---|
| @type | Type declaration (must contain schema:PropertyValue) | 1..* required, contains: PropertyValue | 1..* required, contains: PropertyValue or PropertyValueSpecification | 1..* required, contains: PropertyValue |
| @id | URI identifier for this node | - | 0..1 string | - |
| schema:name | Human-readable label | - | 1 required string | 1 required string |
| schema:description | Textual description | - | 0..1 string | - |
| schema:alternateName | Alternative names | - | 0..* array of strings | - |
| schema:propertyID | Identifier for the property concept | 0..1 string \| {@id} (identifier scheme name; URI-shaped values must be {@id}) | 0..* array of: string \| {@id} \| DefinedTerm | 1..* required array of: string \| {@id} \| DefinedTerm; minItems: 1 |
| schema:value | The property value | 0..1 (conditional) string; required if no schema:url | - | 1 required string \| number \| boolean \| object |
| schema:url | Web-resolvable URL | 0..1 (conditional) string (uri format); required if no schema:value | 0..1 string (uri) \| LabeledLink | - |
| schema:unitText | Unit of measurement as text | - | 0..1 string | 0..1 string |
| schema:unitCode | URI or code for unit of measure | - | 0..1 string \| {@id} \| DefinedTerm | 0..1 string \| DefinedTerm |
| schema:measurementTechnique | How values were obtained | - | 0..1 string \| {@id} \| DefinedTerm | - |
| schema:minValue | Minimum numeric value | - | 0..1 number | - |
| schema:maxValue | Maximum numeric value | - | 0..1 number | - |
