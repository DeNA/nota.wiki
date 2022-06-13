Media items (images, videos) for annotation are not saved to Nota DB. Normally are located in cloud services like S3. Nota offers the concept of pluggable datasources for accessing data in other locations.

Officially Nota has an S3 datasource used for production and a Local File datasource used for development and test.

A new datasource can be added by creating a file for it in the [datasources folder](https://github.com/DeNA/nota/tree/main/packages/nota-server/src/lib/datasource) and referring to it in the [media_sources.datasource](https://github.com/DeNA/nota/wiki/DB-ER#media_sources) field in the DB.

## Datasource definition
A datasource is a javascript module that exports the following methods:

| method | description |
|--|--|
| listResources | List all the directories for a given path |
| listItems | List all the files for a given path |
| statItem | Check if file exists, return file size if it does |
| readItem | Returns file as a ReadableStream |
| writeItem | Writes a WritableStream to a given path |
| getDownloadUrl | Gets a signed download url (only S3) |

Current datasources can be used as examples:
- S3: https://github.com/DeNA/nota/blob/main/packages/nota-server/src/lib/datasource/s3.js
- File: https://github.com/DeNA/nota/blob/main/packages/nota-server/src/lib/datasource/file.js