[OneDrive FileItem](#onedrive-fileitem)

## OneDrive FileItem

``` javascript
{
  "@microsoft.graph.downloadUrl": "https://example.com/personal/moo/_layouts/15/download.aspx?UniqueId=c0fb24f5-8ef1-4a94-8b17-524e465f6da9&Translate=false&tempauth=some_opaque_auth_string&ApiVersion=2.0",
  "createdDateTime": "2019-11-13T19:59:10Z",
  "eTag": "\"{uuid},1\"",
  "id": "12p3oiu4h",
  "lastModifiedDateTime": "2019-11-13T19:59:10Z",
  "name": "BL615d7.aor.111r.xml",
  "webUrl": "https://example.org/files/moo.xml",
  "cTag": "\"c:{uuid},1\"",
  "size": 2270,
  "createdBy": {
    "user": {
      "email": "email@email.moo",
      "id": "uuid",
      "displayName": "Moo Jones"
    }
  },
  "lastModifiedBy": {
    "user": {
      "email": "email@email.moo",
      "id": "uuid",
      "displayName": "Moo Jones"
    }
  },
  "parentReference": {
    "driveId": "opaque_string",
    "driveType": "business",
    "id": "some_id",
    "path": "/drive/root:/moo/mooington"
  },
  "file": {
    "mimeType": "text/xml",
    "hashes": {
      "quickXorHash": "7AVzx90dwGDm4bwtUtP06yIZS3o="
    }
  },
  "fileSystemInfo": {
    "createdDateTime": "2019-11-13T19:59:10Z",
    "lastModifiedDateTime": "2019-11-13T19:59:10Z"
  }
}
```