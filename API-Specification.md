In the examples below the API is running on api.example.com.

## Parameters

* **`objectref`**: A reference to a storage container. In S3 this is a bucket identifier.

## API methods

Each API endpoint is assumed to be associated with a single storage administrative domain, eg a single S3 "region" or cluster. Access to metadata in multiple regions can be provided by a single API endpoint if the region or cluster is encoded as part of the objectref.

### Root JSON-LD object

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