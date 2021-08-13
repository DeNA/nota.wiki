!!! This is a WIP feature specification and might change

!!! Current development in [this](https://github.com/DeNA/nota/tree/dev/video_ai_prediction_graph) branch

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

There is a video Task Template example [here](https://github.com/DeNA/nota/blob/dev/video_ai_prediction_graph/packages/nota-server/testfiles/video_template.json#L6-L20)

Full Task Template definition here:
- [mediaOptions](https://github.com/DeNA/nota/wiki/Annotation-Templates-Schema#media-options-object) object definition
- [timelineVis](https://github.com/DeNA/nota/wiki/Annotation-Templates-Schema#video-timeline-visualization-object) object definition

After we defined the visualizations, we need to provide the data. The data needs to be saved into a JSON file next to the video file. The file must be named as the video file, with `.vis.json` appended. For example, for a `foo.mp4` you will need to create a `foo.mp4.vis.json` file.

## Visualization JSON file format

Visualization files are plain JSON objects, with the `key` needing to match the id we set in the Task Template. The value is an object with a `values` array containing `[video_timestamp_ms, value]` pairs.

We can add as many data points as we want, but the bigger the file, the longer it will take to load and show depending also on the video length.

For example, for the example Task Template we created above, we need to create a JSON file with `prediction_1` and `prediction_2` data.

```
{
  "prediction_1": {
    "values": [[0,0], [100,0.1],...]
  },
  "prediction_2": {
    "values": [[0,0], [100,0.3],...]
  }
}
``` 

There is an example vis file [here](https://github.com/DeNA/nota/blob/dev/video_ai_prediction_graph/packages/nota-server/testfiles/videos/video_1.mp4.vis.json)