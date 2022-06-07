# Architecture
[![](https://mermaid.ink/img/pako:eNqFkE9PwzAMxb-KlXN34tYDEmIgITHEViQObQ9u4tJobVI5KdW07bvj_kEgLuQQJX6_5zznrLQ3pFJVt37UDXKEt23hQJZuLbmYv_iI8E4V3M_3EjabW7ig1hTCBbC3Cz2iCJPySFE3UHsGRyPUtiXBupDvyFiEzA-sKYXsJgEBy8UsXVb3gdDMZnROHo7Wu3_dyx6G6oOxb2AKvJTW1ssId69PkBF_Epc_6ojrfJ6PJIlXiZz53XpGpnimynenbP9c_qmzpAsqUR1xh9bId54nolCxoY4KlcrRIB8LVbircENvMNKDsdGzSmtsAyUKh-izk9MqjTzQN7S1KGN1K3X9ApsFijE)](https://mermaid.live/edit#pako:eNqFkE9PwzAMxb-KlXN34tYDEmIgITHEViQObQ9u4tJobVI5KdW07bvj_kEgLuQQJX6_5zznrLQ3pFJVt37UDXKEt23hQJZuLbmYv_iI8E4V3M_3EjabW7ig1hTCBbC3Cz2iCJPySFE3UHsGRyPUtiXBupDvyFiEzA-sKYXsJgEBy8UsXVb3gdDMZnROHo7Wu3_dyx6G6oOxb2AKvJTW1ssId69PkBF_Epc_6ojrfJ6PJIlXiZz53XpGpnimynenbP9c_qmzpAsqUR1xh9bId54nolCxoY4KlcrRIB8LVbircENvMNKDsdGzSmtsAyUKh-izk9MqjTzQN7S1KGN1K3X9ApsFijE)

## Nota Server
- Language: Node.js
- Framework: Express
- Source Code: https://github.com/DeNA/nota/tree/main/packages/nota-server

Nota Server is composed of an API server and a background operations Worker server. Most of the code is shared, so one package contains source code for both Nota API server and Nota Workers.

### Nota API
Nota API exposes a (rest) API for the Nota Client to use. 

- Executable: https://github.com/DeNA/nota/blob/main/packages/nota-server/src/bin/www

### Nota Worker
Nota Worker handles asynchronous tasks that take too much time to be done synchronously.
Increasing the number of worker servers increases the number of parallel jobs execution.

- Executable: https://github.com/DeNA/nota/blob/main/packages/nota-server/src/bin/worker

#### Nota Worker Asynchronous Services
Source Code: https://github.com/DeNA/nota/tree/main/packages/nota-server/src/services

| Service | Description | Code |
|---------|-------------|------|
| Media Source Fetch | Reads a media source (S3, etc) and registers new media files as available to use in Nota tasks. | https://github.com/DeNA/nota/blob/main/packages/nota-server/src/services/mediaSourceFetchService.js |
| Task Initialize | Creates or updates an annotation task with new/added media files | https://github.com/DeNA/nota/blob/main/packages/nota-server/src/services/taskInitializeService.js |
| Task Export | Exports task annotation results into destination folder | https://github.com/DeNA/nota/blob/main/packages/nota-server/src/services/taskExportService.js |
| Task Maintenance | Performs some batch operations to all task items | https://github.com/DeNA/nota/blob/main/packages/nota-server/src/services/taskMaintenanceService.js |

## Nota Client
- Language: Javascript
- Framework: React
- Source Code: https://github.com/DeNA/nota/tree/main/packages/nota-client

Nota Client is a PWA written in React. It interacts with the Nota API server.
Although it consists of a single React application, the code structure has changed over time as new functionality has been added, and can now be divided into two sub-applications: Dashboard/Administration application and Annotation application. 

### Dashboard/Administration app
The Dashboard and Administration app is newer than the core Annotation app, and uses more modern React patterns.
- Source Code: https://github.com/DeNA/nota/blob/main/packages/nota-client/src/index.js

### Annotation app
Nota v1 consisted mainly of an annotation view and had very few administration options. Most of the Annotation app was reused in Nota v2 and some older files still use older React component definitions.
- Source Code: https://github.com/DeNA/nota/tree/main/packages/nota-client/src/components/annotation

The annotation UI that shows images and draw tools is separated into a different package: svg-image-annotation

#### svg-image-annotation
In order to overcome some React restrictions, the main drawing component was written as a separate library without using React.
- Source Code: https://github.com/DeNA/nota/tree/main/packages/svg-image-annotation

This library is wrapped as a React component to use within nota: https://github.com/DeNA/nota/blob/main/packages/nota-client/src/components/annotation/ImageAnnotation.js