Include the OneDrive file picker script: `<script type="text/javascript" src="https://js.live.net/v7.2/OneDrive.js"></script>`

``` javascript
        var odOptions = {
          clientId: '<client_id_in_azure>',
          action: 'query',
          multiSelect: true,
          viewType: 'all',
          advanced: {
            queryParameters: 'expand=thumbnails,children(expand=thumbnails)'
          },
          success: function (files) {
            // Do stuff here
          },
          cancel: function () { console.log('Picker cancelled'); },
          error: function (error) { console.log(error); }
        };
        OneDrive.open(odOptions);
```

This invocation will bring up the MS authentication. The first time a user logs in through your app, they will be promped to authorize your app to have access to their OneDrive. Assuming they grant access, the OneDrive file picker will appear. The user can select multiple items. If the user selects one or more folders, the configured `queryParameter` above will mean that direct children will be resolved.

For JHUDA, we will need to then recurse through any child folders found to get all files in the selected hierarchy. This can be done without importing any additional libraries. The most straightforward way is to directly make requests to MS Graph. The below snippet 


``` javascript
        const url = `${results.apiEndpoint}me/drive/items/${folderItem.id}/children`;

        const results = await fetch(url, {
          headers: {
            Authorization: `Bearer ${results.accessToken}`
          },
          accept: "application/json;odata.metadata=none"
        });

        const json = await results.json();
```

See [[Sample OneDrive responses]] for example responses.