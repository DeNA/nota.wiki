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
    "framerate": 23,
    "timelineVis": [],
    "timelineVisPresets: []
}
```
| key       | Description                                  | default |
|-----------|----------------------------------------------|---------|
| framerate | Framerate used for the video control buttons | 25      |
| timelineVis | Definition of Video Timeline Visualizations. See [below](https://github.com/DeNA/nota/wiki/Annotation-Templates-Schema#video-timeline-visualization-object)| []     |
| timelineVisPresets | Definition of Video Timeline Visualization Presets. See [below](https://github.com/DeNA/nota/wiki/Annotation-Templates-Schema#video-timeline-visualization-preset-object)| [] |

## Video Timeline Visualization object
```
{
    "id": "prediction_a",
    "label": "Model A",
    "type": "line",
    "min": 0,
    "max": 1,
    "color": "red"
}
```
| key       | Description                                  | default |
|-----------|----------------------------------------------|---------|
| id | Id of the visualization in the Visualizations file | --     |
| label | Label to show in the UI | same as id     |
| type | `line` or `backgroundArea` | `line`     |
| min | Timeline chart Y-axis minimum value (Ignored for type `backgroundArea`) | 0     |
| max | Timeline chart Y-axis maximum value (Ignored for type `backgroundArea`) | 1     |
| color | Line color in css format | red     |

## Video Timeline Visualization Preset object
```
{
    "id": "preset_a",
    "label": "Preset A",
    "vis": ["gt", "prediction_a"]
}
```
| key       | Description                                  | default |
|-----------|----------------------------------------------|---------|
| id | Id of the preset | --     |
| label | Label to show in the UI | --     |
| vis | Array of visualization ids | []     |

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

## Label object
### Boolean Label
```
{
  "name": "invalid",
  "label": "無効",
  "type": "BOOLEAN",
  "hotkey": "i",
  "options": {
    "default": false,
    "required": false,
    "display": "CHECKBOX"
  }
}
```
| key              | Description                                                 | default |
|------------------|-------------------------------------------------------------|---------|
| name             | String. Used as the label id                                | --      |
| label            | String. Showed on the screen                                | --      |
| type             | "BOOLEAN"                                                   | --      |
| hotkey           | String. A key to use as a shortcut for toggle the selection | --      |
| options          | Options object                                              | --      |
| options.default  | Default value                                               | --      |
| options.required | If the label is required in order to complete an annotation | false   |
| options.display  | "CHECKBOX"                                                  | --      |

### Single Selection Label
```
// RADIO / DROPDOWN
{
  "name": "weather",
  "label": "Weather",
  "type": "SINGLE_SELECTION",
  "options": {
    "required": true,
    "items": [
      {
        "label": "Clear",
        "value": "clear",
        "hotkey": "c"
      },
      {
        "label": "Rain",
        "value": "rain",
        "hotkey": "r"
      }
    ],
    "display": "RADIO"
  }
}


// SINGLE SELECTION WITH IMAGE
{
  "name": "signal_type",
  "label": "Signal Type",
  "type": "SINGLE_SELECTION",
  "options": {
    "itemWidth": 57,
    "required": true,
    "items": [
      {
        "imageUrl": "https://example.com/image1.png",
        "label": "Signal 1",
        "value": "1"
      },
      {
        "imageUrl": "https://example.com/image2.png",
        "label": "Signal 2",
        "value": "2"
      }
    ],
    "display": "IMAGE"
  }
}
```
| key                       | Description                                                 | default |
|---------------------------|-------------------------------------------------------------|---------|
| name                      | String. Used as the label id                                | --      |
| label                     | String. Showed on the screen                                | --      |
| type                      | "SINGLE_SELECTION"                                          | --      |
| options                   | Options object                                              | --      |
| options.default           | Default value                                               | --      |
| options.required          | If the label is required in order to complete an annotation | false   |
| options.display           | "RADIO" "DROPDOWN" "IMAGE"                                  | --      |
| options.itemWidth         | (Only for options.display "IMAGE") Number of image pixels   | 50      |
| options.items             | List of items                                               | --      |
| options.items[n].label    | String. Shown on the screen                                 | --      |
| options.items[n].value    | String. Used as the selected value id                       | --      |
| options.items[n].hotkey   | String. A key to use as a shortcut for toggle the selection | --      |
| options.items[n].imageUrl | (Only for options.display "IMAGE") The url to the image     | --      |

### Multiple Selection Label
```

{
  "name": "properties",
  "label": "Properties",
  "type": "MULTIPLE_SELECTION",
  "options": {
    "required": true,
    "items": [
      {
        "label": "Property 1",
        "value": "1",
        "hotkey": "1"
      },
      {
        "label": "Property 2",
        "value": "2",
        "hotkey": "2"
      },
      {
        "label": "Property 3",
        "value": "3",
        "hotkey": "3"
      },
      {
        "label": "Property 3",
        "value": "3",
        "hotkey": "3"
      }
    ]
  }
}
```
| key                     | Description                                                                                        | default |
|-------------------------|----------------------------------------------------------------------------------------------------|---------|
| name                    | String. Used as the label id                                                                       | --      |
| label                   | String. Showed on the screen                                                                       | --      |
| type                    | "MULTIPLE_SELECTION"                                                                               | --      |
| options                 | Options object                                                                                     | --      |
| options.default         | Default value                                                                                      | --      |
| options.required        | If the label is required in order to complete an annotation (at least 1 item needs to be selected) | false   |
| options.items           | List of items                                                                                      | --      |
| options.items[n].label  | String. Shown on the screen                                                                        | --      |
| options.items[n].value  | String. Used as the selected value id                                                              | --      |
| options.items[n].hotkey | String. A key to use as a shortcut for toggle the selection                                        | --      |

### Text Input Label
```
{
  "name": "event_start",
  "label": "Start",
  "type": "TEXT_INPUT",
  "options": {
	"default": "0",
    "required": true,
    "regExp": "^[0-9]*$",
    "description": "Insert the start frame number of the event start"
  }
}
```
| key                 | Description                                                                      | default |
|---------------------|----------------------------------------------------------------------------------|---------|
| name                | String. Used as the label id                                                     | --      |
| label               | String. Showed on the screen                                                     | --      |
| type                | "TEXT_INPUT"                                                                     | --      |
| options             | Options object                                                                   | --      |
| options.default     | Default value (string)                                                           | --      |
| options.required    | If the label is required in order to complete an annotation (it cannot be empty) | false   |
| options.regExp      | Regular expression for validation                                                | "*"     |
| options.description | String. Shown on the screen                                                      | --      |

### Video Timestamp Label
```
{
  "name": "event_start",
  "label": "Start",
  "type": "VIDEO_TIMESTAMP",
  "hotkey": "s",
  "options": {
    "required": true,
    "autoPopulate": true,
    "manuallyEditable": false,
    "description": "Insert the start frame number of the event start"
  }
}
```
| key                      | Description                                                                           | default |
|--------------------------|---------------------------------------------------------------------------------------|---------|
| name                     | String. Used as the label id                                                          | --      |
| label                    | String. Showed on the screen                                                          | --      |
| type                     | "VIDEO_TIMESTAMP"                                                                     | --      |
| hotkey                   | Keyboard shortcut that sets the current time                                          | --      |
| options                  | Options object                                                                        | --      |
| options.default          | Default value (time in ms)                                                            | --      |
| options.description      | String. Shown on the screen                                                           | --      |
| options.required         | If the label is required in order to complete an annotation                           | false   |
| options.autoPopulate     | If true, when creating the MEDIA_LABELS will set the current video time automatically | false   |
| options.manuallyEditable | If true, allows to direct input of the time in ms using the keyboard                  | false   |

### Annotation Group Label
```
{
  "name": "annotation_group",
  "label": "Pose Annotation",
  "type": "ANNOTATION_GROUP",
  "options": {
    "items": [
      {
        "name": "head_bbox",
        "label": "Head Bbox",
        "type": "RECTANGLE",
        "color": "rgba(128,0,0,1)"
      },
      {
        "name": "arm_segmentation",
        "label": "Arm Segmentation",
        "type": "POLYGON",
        "color": "rgba(128,0,0,1)",
        "itemOptions": {
          "default": "0",
          "items": [
            {
              "value": "0",
              "label": "Visible"
            },
            {
              "value": "1",
              "label": "Partially Visible"
            }
          ]
        }
      },
      {
        "name": "key_points",
        "label": "Pose Key Points",
        "type": "POINT_GROUP",
        "options": {
          "items": [
            {
              "name": "right_eye",
              "label": "Right Eye",
              "type": "POINT",
              "color": "rgba(128,0,0,1)",
              "itemOptions": {
                "default": "0",
                "items": [
                  {
                    "value": "0",
                    "label": "Visible"
                  },
                  {
                    "value": "1",
                    "label": "Partially Visible"
                  }
                ]
              }
            },
            {
              "name": "left_eye",
              "label": "Left Eye",
              "type": "POINT",
              "color": "rgba(0,0,180,1)"
            }
          ]
        }
      }
    ]
  }
}
```
| key                                                          | Description                                                                                                  | default |
|--------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|---------|
| name                                                         | String. Used as the label id                                                                                 | --      |
| label                                                        | String. Showed on the screen                                                                                 | --      |
| type                                                         | "ANNOTATION_GROUP"                                                                                           | --      |
| options                                                      | Options object                                                                                               | --      |
| options.items                                                | List of items                                                                                                | --      |
| options.items[n].name                                        | String. Used as the item value id                                                                            | --      |
| options.items[n].label                                       | String. Showed on the screen                                                                                 | --      |
| options.items[n].type                                        | String. The sub-annotation type: "RECTANGLE" "POLYGON" "POINT_GROUP"                                         | --      |
| options.items[n].color                                       | (Only for options.items[n].type "RECTANGLE" AND  "POLYGON") The annotation line color as a rgba string       | --      |
| options.items[n].itemOptions                                 | (Only for options.items[n].type "RECTANGLE" AND  "POLYGON") The item options (if any)                        | --      |
| options.items[n].itemOptions.default                         | (Only for options.items[n].type "RECTANGLE" AND  "POLYGON") The default value for the itemOption             | --      |
| options.items[n].itemOptions.items                           | (Only for options.items[n].type "RECTANGLE" AND  "POLYGON") itemOptions list                                 | --      |
| options.items[n].itemOptions.items[n].value                  | (Only for options.items[n].type "RECTANGLE" AND  "POLYGON") String. The itemOption value                     | --      |
| options.items[n].itemOptions.items[n].label                  | (Only for options.items[n].type "RECTANGLE" AND  "POLYGON") String. The itemOption label shown on the screen | --      |
| options.items[n].options                                     | (Only for options.items[n].type "POINT_GROUP") The point group options                                       | --      |
| options.items[n].options.items                               | (Only for options.items[n].type "POINT_GROUP") The point group point list                                    | --      |
| options.items[n].options.items[n].name                       | (Only for options.items[n].type "POINT_GROUP")  String. Used as the item value id                            | --      |
| options.items[n].options.items[n].label                      | (Only for options.items[n].type "POINT_GROUP")  String. Shown on the screen                                  | --      |
| options.items[n].options.items[n].type                       | (Only for options.items[n].type "POINT_GROUP") "POINT"                                                       | --      |
| options.items[n].options.items[n].color                      | (Only for options.items[n].type "POINT_GROUP")  The annotation line color as a rgba string                   | --      |
| options.items[n].options.items[n].itemOptions                | (Only for options.items[n].type "POINT_GROUP") The item options (if any)                                     | --      |
| options.items[n].options.items[n].itemOptions.default        | (Only for options.items[n].type "POINT_GROUP") The default value for the itemOption                          | --      |
| options.items[n].options.items[n].itemOptions.items          | (Only for options.items[n].type "POINT_GROUP") itemOptions list                                              | --      |
| options.items[n].options.items[n].itemOptions.items[n].value | (Only for options.items[n].type "POINT_GROUP") String. The itemOption value                                  | --      |
| options.items[n].options.items[n].itemOptions.items[n].label | (Only for options.items[n].type "POINT_GROUP") String. The itemOption label shown on the screen              | --      |

