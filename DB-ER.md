[![](https://mermaid.ink/img/pako:eNqFkkuOgzAMhq-CvK44AOuZE8wWCbnEpSkkRolZjIC7N5S0Q0rbyc7x59dvj1CzIiiA3JfGxqEpbRbe4Mn5bJrynMebUQm3ZH1WZGf075jG8dAvTAlH6tg2PhMuYcV7xxeq5RER7b-gR-JnUtC3lZDpOxT6SBpSGivPg6tTMHUktA6ZX7Dr946sBJt_m02A9WM7yq7iHkHvdWMNWdmBiW_mPJ-muIpF99VJaiP8pmbE08EdnciRDcK845_Lvl7wJi6OgtayoGi2_oNiFz5WNwU2zP3BAQw5g1qFGx0XXwlyJkMlLE0odO1Sfg7c0KtwHt9KCzsoTth5OgAOwj-_toZC3EB3KJ56pOYrDnUKvg)](https://mermaid.live/edit#pako:eNqFkkuOgzAMhq-CvK44AOuZE8wWCbnEpSkkRolZjIC7N5S0Q0rbyc7x59dvj1CzIiiA3JfGxqEpbRbe4Mn5bJrynMebUQm3ZH1WZGf075jG8dAvTAlH6tg2PhMuYcV7xxeq5RER7b-gR-JnUtC3lZDpOxT6SBpSGivPg6tTMHUktA6ZX7Dr946sBJt_m02A9WM7yq7iHkHvdWMNWdmBiW_mPJ-muIpF99VJaiP8pmbE08EdnciRDcK845_Lvl7wJi6OgtayoGi2_oNiFz5WNwU2zP3BAQw5g1qFGx0XXwlyJkMlLE0odO1Sfg7c0KtwHt9KCzsoTth5OgAOwj-_toZC3EB3KJ56pOYrDnUKvg)

### users
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00100-create-users.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/user.js)

|  | | | |
|---|---|---|---|
| id | INT | PK |  |
| username | VARCHAR(191) | UNIQUE |  |
| email | VARCHAR(191) | UNIQUE |  |
| password | VARCHAR |  |  |
| status | INT | | 0 - NOT_READY / DELETED <br/> 1 - READY <br/> 2 - SUPER_ADMIN |
| authenticator | INT | |  |
| created_at | DATETIME |  |  |
| updated_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |
| updated_by | INT | FK | users.id |

### user_tokens
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00110-create-user_tokens.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/userToken.js)

|  | | | |
|---|---|---|---|
| id | INT | PK |  |
| user_id | INT | FK | users.id  |
| token | VARCHAR(191) | UNIQUE |  |
| expire | DATETIME |  |  |
| created_at | DATETIME |  |  |

### user_groups
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00120-create-user_groups.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/userGroup.js)

|  | | | |
|---|---|---|---|
| user_id | INT | PK, FK | users.id |
| name | VARCHAR(191) | PK |  |
| created_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |

### projects
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00200-create-projects.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/project.js)

|  | | | |
|---|---|---|---|
| id | INT | PK |  |
| name | VARCHAR(191) | UNIQUE |  |
| status | INT | | 0 - NOT_READY / DELETED <br/> 1 - READY <br/> 100 - DELETED |
| created_at | DATETIME |  |  |
| updated_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |
| updated_by | INT | FK | users.id |

### project_groups
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00220-create-project_groups.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/projectGroup.js)

|  | | | |
|---|---|---|---|
| project_id | INT | PK, FK | projects.id |
| name | VARCHAR(191) | PK |  |
| type | INT | PK | 100 - ANNOTATOR <br/> 200 - PROJECT_ADMIN |
| created_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |

### media_sources
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00300-create-media_sources.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/mediaSource.js)

|  | | | |
|---|---|---|---|
| id | INT | PK |  |
| name | VARCHAR(191) | UNIQUE |  |
| description | TEXT | | |
| project_id | INT | FK | projects.id  |
| datasource | VARCHAR | | refers to one of the [datasources](https://github.com/DeNA/nota/tree/main/packages/nota-server/src/lib/datasource) |
| status | INT | | -2 - UPDATING ERROR <br/> -1 - CREATING ERROR<br/> 0 - CREATING<br/> 1 - UPDATING<br/>50 - HIDDEN<br/>100 - READY |
| config | TEXT | | JSON format configuration |
| is_fetch_sheduled | TINYINT(1) | | automatic fetch items schedule on/off |
| fetch_schedule | TEXT | | JSON format fetch_schedule configuration. Example (lastExecution is populated automatically):<br/> `{"lastExecution":1565934480,"config":{"cron":"* */3 * * *","userId":1}}` |
| created_at | DATETIME |  |  |
| updated_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |
| updated_by | INT | FK | users.id |

### media_items
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00350-create-media_items.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/mediaItem.js)

|  | | | |
|---|---|---|---|
| id | INT | PK |  |
| media_source_id | INT | FK | media_sources.id  |
| name | VARCHAR | | filename |
| path | VARCHAR | | path to file within media source |
| metadata | TEXT | | JSON format item metadata |
| status | INT | | -100 - DELETED <br/> 0 - NOT FOUND<br/> 1 - OK |
| config | TEXT | | JSON format configuration |
| created_at | DATETIME |  |  |
| updated_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |
| updated_by | INT | FK | users.id |

### media_item_tags
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00360-create-media_item_tags.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/mediaItemTag.js)

|  | | | |
|---|---|---|---|
| media_item_id | INT | PK,FK | media_items.id  |
| name | VARCHAR(191) | PK | filename |
| type | INT | | 1 - STRING <br/> 2 - INTEGER<br/> 3 - DATETIME |
| value_string | VARCHAR | |  |
| value_integer | INT | |  |
| value_datetime | DATETIME | |  |

### task_templates
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00400-create-task_templates.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/taskTemplate.js)

|  | | | |
|---|---|---|---|
| id | INT | PK |  |
| name | VARCHAR(191) | |  |
| description | TEXT | | |
| project_id | INT | FK | projects.id  |
| template | TEXT | | template in json format. [Format definition](https://github.com/DeNA/nota/wiki/Annotation-Templates-Schema) |
| created_at | DATETIME |  |  |
| updated_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |
| updated_by | INT | FK | users.id |

### tasks
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00500-create-tasks.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/task.js)

|  | | | |
|---|---|---|---|
| id | INT | PK |  |
| name | TEXT | |  |
| description | TEXT | | |
| project_id | INT | FK | projects.id  |
| task_template_id | INT | FK | task_templates.id  |
| media_source_id | INT | FK | media_sources.id  |
| media_source_config | TEXT | | task config in json format |
| status | INT | | -100 DELETED<br/>-2 - UPDATING ERROR<br/>-1 - CREATING ERROR<br/>0 - CREATING<br/>1 - UPDATING<br/>50 - HIDDEN<br/>100 - READY<br/>500 - DONE<br/> |
| is_fetch_sheduled | TINYINT(1) | | automatic fetch items schedule on/off |
| is_export_sheduled | TINYINT(1) | | automatic completed items export schedule on/off |
| fetch_schedule | TEXT | | JSON format fetch_schedule configuration. Example (lastExecution is populated automatically):<br/> `{"lastExecution":1565934480,"config":{"cron":"* */3 * * *","userId":1}}` |
| export_schedule | TEXT | | JSON format export_schedule configuration. Example (lastExecution is populated automatically):<br/> `{"lastExecution":1565934480,"config":{"cron":"* */3 * * *","userId":1}}` |
| created_at | DATETIME |  |  |
| updated_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |
| updated_by | INT | FK | users.id |

### task_assignments
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00501-create-task_assignments.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/taskAssignment.js)

|  | | | |
|---|---|---|---|
| id | INT | PK |  |
| task_id | INT | FK | tasks.id  |
| status | INT | | -1 - ERROR<br/>0 - CREATING<br/>100 - ANNOTATION_READY<br/>500 - DONE<br/> |
| annotator | INT | FK | users.id<br/>Assigned user  |
| created_at | DATETIME |  |  |
| updated_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |
| updated_by | INT | FK | users.id |

### task_items
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00600-create-task_items.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/taskItem.js)

|  | | | |
|---|---|---|---|
| id | INT | PK |  |
| media_item_id | INT | FK | media_items.id  |
| task_id | INT | FK | tasks.id  |
| task_assignment_id | INT | FK | task_assignments.id  |
| status | INT | | 0 - ANNOTATION_NOT_DONE<br/>1 - ANNOTATION_DONE |
| created_at | DATETIME |  |  |
| updated_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |
| updated_by | INT | FK | users.id |
| completed_by | INT | FK | users.id<br/>First time completed user |

### annotations
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00700-create-annotations.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/annotation.js)

|  | | | |
|---|---|---|---|
| id | INT | PK |  |
| task_item_id | INT | FK | task_items.id  |
| boundaries | TEXT |  | JSON with annotation boundaries (bbox coordinates, polygon points, etc) |
| labels | TEXT |  | JSON with labelling values |
| labels_name | VARCHAR |  | Annotation type as defined in task template |
| status | INT | | 0 - NOT_DONE<br/>1 - DONE |
| created_at | DATETIME |  |  |
| updated_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |
| updated_by | INT | FK | users.id |

### job_tasks
[Migration](https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00800-create-job_tasks.js) /
[Model](https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/jobTask.js)

|  | | | |
|---|---|---|---|
| id | INT | PK |  |
| project_id | INT | FK | projects.id  |
| resource_id | INT |  | tasks.id or media_sources.id depending on the task  |
| task | INT | | 1 - MEDIA_SOURCE_FETCH<br/>2 - TASK_FETCH<br/>3 - TASK_EXPORT<br/>4 - TASK_MAINTENANCE |
| type | INT | | 1 - ADHOC<br/>2 - SCHEDULED |
| status | INT | | 0 - NOT_STARTED<br/>1 - ONGOING<br/>10 - OK<br/>-1 - ERROR |
| config | TEXT | | JSON format task configuration |
| created_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |
| started_at | DATETIME |  |  |
| finished_at | DATETIME |  |  |