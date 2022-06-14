Nota can import and export annotation data in different formats defined in parsers. It includes a json parser but other parsers can be added by creating a javascript file with the required methods in the [parsers folder](https://github.com/DeNA/nota/tree/main/packages/nota-server/src/lib/parser)

To use a parser, it should be defined as the `parser` field in the [Task Template](https://github.com/DeNA/nota/wiki/Annotation-Templates-Schema#main-object)

## Parser Definition
A parser is a javascript module that exports the following methods:

| method | description |
|--|--|
| serialize | Receives a [Task Item](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/taskItem.js) with its [Annotations](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/annotation.js) and returns a tupple [filename, file contents] |
| parse | Receives file contents and returns an empty [Task Item](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/taskItem.js) with an array of [Annotation](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/annotation.js) |

Current parsers can be used as examples:
- jsonv2: https://github.com/DeNA/nota/blob/main/packages/nota-server/src/lib/parser/jsonv2.js