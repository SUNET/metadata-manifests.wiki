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