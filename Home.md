# Metadata Manifests

Metadata manifest is an API and a JSON-LD schema used to provide discovery for metadata associated with datasets (primarily) in object stores. The reference implementation provides discovery, indexing and metadata access for S3-based object stores using the BagIt ([RFC 8493](https://tools.ietf.org/html/rfc8493)) File Packaging Format version 1.0 as the convention for how data is organized.

## Problem statement

In a heterogeneous ecosystem of storage-services it is challenging to build user-facing applications presenting a coherent view of datasets and associated metadata. For instance presenting all objects owned by a particular agent (individual, project or organization) or discovering DC metadata across multiple storage platforms is problematic.

The proposed API and schema relies on JSON-LD to provide a simple mechanism for discovery of metadata based on linked data. This proposal does not propose new schema for dataset metadata but instead references existing ontologies. 

## Architecture

[[images/metadata-manifests-architecture.svg]]

* We make no assumptions that metadata consumers are able to access the actual data. This is a user choice.
* In our reference implementation we use the BagIt File Container specification ([RFC 8493](https://tools.ietf.org/html/rfc8493)) but that is not part of our proposed API
* The proposed API layers over the S3 storage API and works exclusively on/with JSON-LD objects

## Object Model

[[images/metadata-manifests-objectmodel.svg]]
