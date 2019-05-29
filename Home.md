# Metadata Manifests

Metadata manifest is an API and a JSON-LD schema used to provide discovery for metadata associated with datasets (primarily) in object stores. The reference implementation provides discovery, indexing and metadata access for S3-based object stores using the BagIt ([RFC 8493](https://tools.ietf.org/html/rfc8493)) File Packaging Format version 1.0 as the convention for how data is organized.

## Problem statement

In a heterogeneous ecosystem of storage-services it is challenging to build user-facing applications presenting a coherent view of datasets and associated metadata. For instance presenting all objects owned by a particular agent (individual, project or organization) or discovering DC metadata across multiple storage platforms is problematic.

The proposed API and schema relies on JSON-LD to provide a simple mechanism for discovery of metadata based on linked data. This proposal does not propose new schema for dataset metadata but instead references existing ontologies. 

## Architecture

[[images/metadata-manifests-architecture.svg]]

* We make no assumptions that metadata consumers are able to access the actual data. This is a user choice.
* In our reference implementation we use the BagIt File Container specification but that is not part of the proposed API - other ways to organize data is possible.
* The proposed API layers over the S3 storage API and works exclusively on/with JSON-LD objects
* The API provides REST access to a JSON-LD object implementing the object model below. By de-referencing the links in the _manifest_ it is possible to find associated metadata objects. The manifest also includes information about which schema each metadata object implements.

## Object Model

[[images/metadata-manifests-objectmodel.svg]]

* A manifest is a list of IRIs referencing a metadata object associated with the resource of the JSON-LD
* Each manifest member IRI has an associated schema IRI which references the schema (type) of the manifest member.

Simply put a metadata manifest is a list of typed metadata references. In our reference implementation the JSON-LD object represents a view of the "tag files" in the BagIt container. In addition the model relies on a couple of Dublin Core terms to define the publisher and rights holder of the container. This is intended to be used for discovery purposes.

## JSON-LD context

```json-ld
{
  "@context": {
	  "mm": "https://github.com/SUNET/metadata-manifest",
	  "dct": "http://purl.org/dc/terms/",
	  "manifest": { "@id": "metalink:manifest", "@type": "@id" },
	  "schema": { "@id": "metalink:schema", "@type": "@id" },
	  "publisher": { "@id": "dct:publisher" },
	  "creator": { "@id": "dct:creator" },
	  "rightsHolder": { "@id": "dct:rightsHolder" },
    	  "description": { "@id": "dc:description" }
  },
  "@id": "https://github.com/SUNET/metadata-manifest",
  "publisher": "Swedish University Network (SUNET)",
  "creator": "Leif Johansson <leifj@sunet.se>",
  "description": "A json-ld schema describing collections of metadata and their relationships."
}
```