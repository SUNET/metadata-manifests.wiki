In the examples below the API is running on api.example.com.

## Parameters

* **`objectref`**: A reference to a storage container. In S3 this is a bucket identifier.

## API methods

Each API endpoint is assumed to be associated with a single storage administrative domain, eg a single S3 "region" or cluster. Access to metadata in multiple regions can be provided by a single API endpoint if the region or cluster is encoded as part of the objectref.

### Root JSON-LD object

The client performs a GET request on `/manifest/{objectref}` to obtain a JSON-LD object. The 'manifest' key in the JSON object is a list of JSON objects with two keys: an `@id` referencing a metadata object an a `schema` key referencing the type of schema - this MUST be the URI of the schema - i.e the schema namespace URI.

In the example below relative URIs are used for readability but the server could choose to return compact or flattened JSON-LD instead.

**Example**
```
GET /manifest/{objectref}
Content-Type: application/ld+json
...
{
   "@context": "https://metadata-manifests.github.io/mm.jsonld",{
      "dc": "https://purl.org/dc/elements/1.1",
      "@base": "https://api.example.com/manifest/{objectref}/"
   }
   "manifest": [
      {"@id": "some-dc-meta1.xml", "schema": "dc:"}
   ]
}
```