* [OneDrive FileItem](#onedrive-fileitem)
* [OneDrive File Picker response](#onedrive-file-picker-response)

-----------------

## OneDrive File Picker response

``` javascript
{
  "webUrl": null,
  "value": [
    {
      "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#drives('<drive_id>')/items/$entity",
      "createdDateTime": "2019-11-13T19:57:53Z",
      "eTag": "\"{uuid},1\"",
      "id": "<thing_id>",
      "lastModifiedDateTime": "2019-11-13T19:57:53Z",
      "name": "dir-name",
      "webUrl": "<url>",
      "cTag": "\"c:{uuid},0\"",
      "size": 1511163,
      "createdBy": {
        "user": {
          "email": "jones@example.com",
          "id": "uuid",
          "displayName": "Moo Jones"
        }
      },
      "lastModifiedBy": {
        "user": {
          "email": "jones@example.com",
          "id": "uuid",
          "displayName": "Moo Jones"
        }
      },
      "parentReference": {
        "driveId": "<drive_id>",
        "driveType": "business",
        "id": "<parent_id>",
        "path": "/drives/<drive_id>/root:"
      },
      "fileSystemInfo": {
        "createdDateTime": "2019-11-13T19:57:53Z",
        "lastModifiedDateTime": "2019-11-13T19:57:53Z"
      },
      "folder": {
        "childCount": 2
      },
      "children@odata.context": "https://graph.microsoft.com/v1.0/$metadata#drives('<drive_id>')/items('<thing_id>')/children",
      "children": [
        {
          "createdDateTime": "2019-11-13T19:57:54Z",
          "eTag": "\"{uuid},1\"",
          "id": "<thing_id>",
          "lastModifiedDateTime": "2019-11-13T19:57:54Z",
          "name": "BL531k6",
          "webUrl": "<url>",
          "cTag": "\"c:{uuid},0\"",
          "size": 82873,
          "createdBy": {
            "user": {
              "email": "jones@example.com",
              "id": "uuid",
              "displayName": "Moo Jones"
            }
          },
          "lastModifiedBy": {
            "user": {
              "email": "jones@example.com",
              "id": "uuid",
              "displayName": "Moo Jones"
            }
          },
          "parentReference": {
            "driveId": "<drive_id>",
            "driveType": "business",
            "id": "<parent_id>",
            "path": "/drives/<drive_id>/root:/fakeaor"
          },
          "fileSystemInfo": {
            "createdDateTime": "2019-11-13T19:57:54Z",
            "lastModifiedDateTime": "2019-11-13T19:57:54Z"
          },
          "folder": {
            "childCount": 45
          },
          "thumbnails@odata.context": "https://graph.microsoft.com/v1.0/$metadata#drives('<drive_id>')/items('<thing_id>')/children('<thing_id>')/thumbnails",
          "thumbnails": []
        },
        {
          "createdDateTime": "2019-11-13T19:57:54Z",
          "eTag": "\"{uuid},1\"",
          "id": "<thing_id>",
          "lastModifiedDateTime": "2019-11-13T19:57:54Z",
          "name": "file-name",
          "webUrl": "<url>",
          "cTag": "\"c:{uuid},0\"",
          "size": 1428290,
          "createdBy": {
            "user": {
              "email": "jones@example.com",
              "id": "uuid",
              "displayName": "Moo Jones"
            }
          },
          "lastModifiedBy": {
            "user": {
              "email": "jones@example.com",
              "id": "uuid",
              "displayName": "Moo Jones"
            }
          },
          "parentReference": {
            "driveId": "<drive_id>",
            "driveType": "business",
            "id": "<parent_id>",
            "path": "/drives/<drive_id>/root:/fakeaor"
          },
          "fileSystemInfo": {
            "createdDateTime": "2019-11-13T19:57:54Z",
            "lastModifiedDateTime": "2019-11-13T19:57:54Z"
          },
          "folder": {
            "childCount": 469
          },
          "thumbnails@odata.context": "https://graph.microsoft.com/v1.0/$metadata#drives('<drive_id>')/items('<thing_id>')/children('<thing_id>')/thumbnails",
          "thumbnails": []
        }
      ],
      "thumbnails@odata.context": "https://graph.microsoft.com/v1.0/$metadata#drives('<drive_id>')/items('<thing_id>')/thumbnails",
      "thumbnails": []
    },
    {
      "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#drives('<drive_id>')/items/$entity",
      "@microsoft.graph.downloadUrl": "<download_url>",
      "createdDateTime": "2015-06-03T13:29:49Z",
      "eTag": "\"{uuid},3\"",
      "id": "<thing_id>",
      "lastModifiedDateTime": "2015-06-03T13:29:49Z",
      "name": "file-name",
      "webUrl": "url",
      "cTag": "\"c:{uuid},1\"",
      "size": 37717,
      "createdBy": {
        "user": {
          "email": "jones@example.com",
          "id": "uuid",
          "displayName": "Moo Jones"
        }
      },
      "lastModifiedBy": {
        "user": {
          "email": "jones@example.com",
          "id": "uuid",
          "displayName": "Moo Jones"
        }
      },
      "parentReference": {
        "driveId": "<drive_id>",
        "driveType": "business",
        "id": "<parent_id>",
        "path": "/drives/<drive_id>/root:"
      },
      "file": {
        "mimeType": "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
        "hashes": {
          "quickXorHash": "SDtE7IGZzwCcExhfPnkswsg91no="
        }
      },
      "fileSystemInfo": {
        "createdDateTime": "2015-06-03T13:29:49Z",
        "lastModifiedDateTime": "2015-06-03T13:29:49Z"
      },
      "thumbnails@odata.context": "https://example.org/some-image/thumbnails",
      "thumbnails": [
        {
          "id": "0",
          "large": {
            "height": 440,
            "url": "https://example.org/some-image",
            "width": 340
          },
          "medium": {
            "height": 176,
            "url": "https://example.org/some-image",
            "width": 136
          },
          "small": {
            "height": 96,
            "url": "https://example.org/some-image",
            "width": 74
          }
        }
      ]
    }
  ],
  "accessToken": "<opaque_string>",
  "apiEndpoint": "https://graph.microsoft.com/v1.0/"
}
```

## OneDrive FileItem

``` javascript
{
  "@microsoft.graph.downloadUrl": "https://example.com/personal/moo/_layouts/15/download.aspx?UniqueId=uuid&Translate=false&tempauth=some_opaque_auth_string&ApiVersion=2.0",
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