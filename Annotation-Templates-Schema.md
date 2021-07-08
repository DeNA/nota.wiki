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

## Media Options object
```
{
    "framerate": 23
}
```
| key       | Description                                  | default |
|-----------|----------------------------------------------|---------|
| framerate | Framerate used for the video control buttons | 25      |

## Annotation object
```
{
  "name": "person",
  "label": "Person",
  "type": "RECTANGLE",
  "hotkey": "z",
  "labels": []
}
```
| key                                             | Description                                                                                                                                                                                                                                 | default |
|-------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| name                                            | String. Used as the annotation type id                                                                                                                                                                                                      | --      |
| label                                           | String. Showed on the screen                                                                                                                                                                                                                | --      |
| type                                            | "RECTANGLE"<br>"POLYGON"<br>"POINT"<br>"MEDIA_LABELS"                                                                                                                                                     | --      |
| hotkey                                          | String. A key to use as a shortcut for start/stop creating an annotation                                                                                                                                                                    | --      |
| options                                         | Options object                                                                                                                                                                                                                              |         |
| options.color                                   | String in css compatible format Defines a color for the annotation box/poligon/point                                                                                                                                                        | red     |
| options.minWidth                                | (Only "RECTANGLE") Box minimum width size in pixels                                                                                                                                                                                         |         |
| options.minHeight                               | (Only "RECTANGLE") Box minimum height size in pixels                                                                                                                                                                                        |         |
| options.autoCreate                              | (Only "MEDIA_LABELS") If set to true, media annotation is created automatically for each media item                                                                                                                                         | false   |
| options.undeletable                             | (Only "MEDIA_LABELS") If set to true, created media annotations cannot be deleted                                                                                                                                                           | false   |
| options.videoEvent.start options.videoEvent.end | (Only "MEDIA_LABELS" with at least 2 "VIDEO_TIMESTAMP" labels) If start and end set, event will be shown in video seek bar for review start should refer to the start timestamp label name end should refer to the end timestamp label name | --      |
| labels                                          | List of label objects. See below.                                                                                                                                                                                                           | [ ]     |

