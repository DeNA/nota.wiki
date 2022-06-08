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
| datasource | STRING | | refers to one of the [datasources](https://github.com/DeNA/nota/tree/main/packages/nota-server/src/lib/datasource) |
| status | INT | | -2 - UPDATING ERROR <br/> -1 - CREATING ERROR<br/> 0 - CREATING<br/> 1 - UPDATING<br/>50 - HIDDEN<br/>100 - READY |
| config | TEXT | | JSON format configuration |
| is_fetch_sheduled | TINYINT(1) | | |
| fetch_schedule | TEXT | | JSON format fetch_schedule configuration |
| created_at | DATETIME |  |  |
| updated_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |
| updated_by | INT | FK | users.id |