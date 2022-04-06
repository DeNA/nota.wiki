## What are Video Timeline Visualizations

Video Timeline Visualizations allow you to visualize a timeline chart. For example, it can be used to visualize model prediction data and compare it with human made annotations, or to help the annotation process. Multiple lines can be shown at the same time.

If we click in a data point, the video time will be set to that time.

![image](https://user-images.githubusercontent.com/3665307/129306547-3500584a-8bfd-4260-9b74-e1fd1c868732.png)

## How to use

We need to define the visualizations we want to use for each Task in the Task Template. Visualizations are defined as objects inside the `timelineVis` array under `mediaOptions`. 

Example
```
{
  ...
  "mediaOptions": {
    "timelineVis": [
      {
        "id": "gt",
        "label": "GT",
        "min": 0,
        "max": 1,
        "type": "backgroundArea",
        "color": "orange"
      },
      {
        "id": "prediction_1",
        "label": "Model 1.0",
        "min": 0,
        "max": 1,
        "color": "red"
      },
      {
        "id": "prediction_2",
        "label": "Model 2.0",
        "min": 0,
        "max": 1,
        "color": "blue"
      }
    ]
  },
  ...
```

There is a video Task Template example [here](https://github.com/DeNA/nota/blob/main/packages/nota-server/testfiles/video_template.json)

Full Task Template definition here:
- [mediaOptions](https://github.com/DeNA/nota/wiki/Annotation-Templates-Schema#media-options-object) object definition
- [timelineVis](https://github.com/DeNA/nota/wiki/Annotation-Templates-Schema#video-timeline-visualization-object) object definition

After we defined the visualizations, we need to provide the data. The data needs to be saved into a JSON file next to the video file. The file must be named as the video file, with `.vis.json` appended. For example, for a `foo.mp4` you will need to create a `foo.mp4.vis.json` file.

## Visualization JSON file format

### Single JSON file

Visualization files are plain JSON objects, with the `key` needing to match the id we set in the Task Template. The value for the lines is an object with a `values` array containing `[video_timestamp_ms, value]` pairs. The value for the background areas is an array containing `[area_start_timestamp_ms, area_end_timestamp_ms]` pairs.

We can add as many data points as we want, but the bigger the file, the longer it will take to load and show depending also on the video length.

For example, for the example Task Template we created above, we need to create a JSON file with `prediction_1`, `prediction_2` and `gt` data.

```
{
  "prediction_1": {
    "values": [[0,0], [100,0.1],...]
  },
  "prediction_2": {
    "values": [[0,0], [100,0.3],...]
  },
  "gt": {
    "values": [[350,800], [1050,1309],...]
  },
}
``` 

There is an example of a single vis file [here](https://github.com/DeNA/nota/blob/main/packages/nota-server/testfiles/videos/video_1.mp4.vis.json)

### Multiple JSON Files

The format is similar to the one defined above in Single JSON File, but each prediction is separated into its own file.
Following the same example, if we have `prediction_1`, `prediction_2` and `gt`, we need to create a JSON file for each one, and add the vis id into the filename.

**prediction_1**

`foo.mp4.vis.prediction_1.json`
```
{
  "values": [[0,0], [100,0.1],...]
}
```

**prediction_2**

`foo.mp4.vis.prediction_2.json`
```
{
  "values": [[0,0], [100,0.3],...]
}
```

**gt**

`foo.mp4.vis.gt.json`
```
{
  "values": [[350,800], [1050,1309],...]
}
```

There is an example of multiple vis files [here](https://github.com/DeNA/nota/blob/main/packages/nota-server/testfiles/videos/)
```
video_2.mp4.vis.GT.json
video_2.mp4.vis.prediction_1.json
```

## Visualization Presets

Sometimes the number of predictions grows over time when developing new models. Visualization presets allows us to define combinations of predictions that we want to see together.

<img width="658" alt="image" src="https://user-images.githubusercontent.com/3665307/161880531-b1e5139a-3f74-4e96-860d-32a4de2284a0.png">

Visualization Presets can defined inside the `timelineVisPresets` property in the task template as defined [here](https://github.com/DeNA/nota/wiki/Annotation-Templates-Schema#media-options-object)