[![](https://mermaid.ink/img/pako:eNqFkkuOgzAMhq-CvK44AOuZE8wWCbnEpSkkRolZjIC7N5S0Q0rbyc7x59dvj1CzIiiA3JfGxqEpbRbe4Mn5bJrynMebUQm3ZH1WZGf075jG8dAvTAlH6tg2PhMuYcV7xxeq5RER7b-gR-JnUtC3lZDpOxT6SBpSGivPg6tTMHUktA6ZX7Dr946sBJt_m02A9WM7yq7iHkHvdWMNWdmBiW_mPJ-muIpF99VJaiP8pmbE08EdnciRDcK845_Lvl7wJi6OgtayoGi2_oNiFz5WNwU2zP3BAQw5g1qFGx0XXwlyJkMlLE0odO1Sfg7c0KtwHt9KCzsoTth5OgAOwj-_toZC3EB3KJ56pOYrDnUKvg)](https://mermaid.live/edit#pako:eNqFkkuOgzAMhq-CvK44AOuZE8wWCbnEpSkkRolZjIC7N5S0Q0rbyc7x59dvj1CzIiiA3JfGxqEpbRbe4Mn5bJrynMebUQm3ZH1WZGf075jG8dAvTAlH6tg2PhMuYcV7xxeq5RER7b-gR-JnUtC3lZDpOxT6SBpSGivPg6tTMHUktA6ZX7Dr946sBJt_m02A9WM7yq7iHkHvdWMNWdmBiW_mPJ-muIpF99VJaiP8pmbE08EdnciRDcK845_Lvl7wJi6OgtayoGi2_oNiFz5WNwU2zP3BAQw5g1qFGx0XXwlyJkMlLE0odO1Sfg7c0KtwHt9KCzsoTth5OgAOwj-_toZC3EB3KJ56pOYrDnUKvg)

### users
https://github.com/DeNA/nota/blob/main/packages/nota-server/migrations/00100-create-users.js
https://github.com/DeNA/nota/blob/main/packages/nota-server/src/models/user.js

|  | | | |
|---|---|---|---|
| id | INT | PK |  |
| username | VARCHAR(191) |  |  |
| email | VARCHAR(191) |  |  |
| password | VARCHAR |  |  |
| status | INT | | 0 - NOT_READY / DELETED <br/> 1 - READY <br/> 2 - SUPER_ADMIN |
| authenticator | INT | |  |
| created_at | DATETIME |  |  |
| updated_at | DATETIME |  |  |
| created_by | INT | FK | users.id  |
| updated_by | INT | FK | users.id |