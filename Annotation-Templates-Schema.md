# Template Schema

## Main object
```js
{
  "parser": "jsonv2",
  "options": {},
  "mediaOptions": {},
  "mediaType": "IMAGE",
  "mediaExtensions": ["jpg", "png"],
  "annotations": []
}
```
| key             | Description                                | default   |
|-----------------|--------------------------------------------|-----------|
| parser          | use "jsonv2"                               | --        |
| options         | Options object. See below.                 | see below |
| mediaOptions    | Media related options object. See below.   | see below |
| mediaType       | IMAGE or VIDEO                             | --        |
| mediaExtensions | Media extensions array                     | --        |
| annotations     | Annotations config object list. See below. | []        |


## Options object
```
{
    "annotationPaneWidth": 0.6,
    "showReview": true,
 	"showMetadataFields": [
      "stringFilter",
      [
        "nested.nested.integerFilter",
        "nestedInteger"
      ]
  }
```

|key|Description|default|
|--- |--- |--- |
|annotationPaneWidth|a value between 0 and 1 representing the percentage of the screen used by the main image|0.5|
|showReview|true for showing a small review of the selected labels under the annotation images|false|
|showMetadataFields|A list of metadata fields to be shown in the annotation view<br>List items can be metadata property paths:<br><pre>"topLevelProperty"<br>"nested.level.property"</pre><br>Or tuples with [property path, label] format:<br><pre>["topLevelProperty", "myTopLevelPropertyLabel"]<br>["nested.level.property", "anotherLabelforNestedItem"]</pre><br>Example of metadata and showMetadataFields<pre>// Image/Video Metadata (JSON) (inside image.png.meta.json file next to the media<br>{<br>&nbsp;&nbsp;"time": "20190101170000",<br>&nbsp;&nbsp;"uid": "foobar",<br>&nbsp;&nbsp;"options": {<br>&nbsp;&nbsp;&nbsp;&nbsp;"a": "option A",<br>&nbsp;&nbsp;&nbsp;&nbsp;"b": "option B"<br>&nbsp;&nbsp;}<br>}<br><br>// showMetadataFields for showing uid and options.b with custom labels<br>showMetadataFields: [["uid", "UID"],["options.b", "b"]]</pre>- When no showMetadataFields is set, no space is used in the UI<br>- When showMetadataFields is set but value does not exist, only label is shown|[]|