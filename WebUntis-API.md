This page contains information about the WebUntis API and how we can use it.

## Infomation
|||
|---|---|
|API key|`b4be51b712295d7e9dd122239a1826eb3d176a3d`|
|URL|[https://api.webuntis.dk/api/](https://api.webuntis.dk/api/)|
|Index|[https://api.webuntis.dk/api/index](https://api.webuntis.dk/api/index?api_key=b4be51b712295d7e9dd122239a1826eb3d176a3d)|
|Docs|[https://api.webuntis.dk/api/docs](https://api.webuntis.dk/api/docs)|

Add `?api_key=[key]` to URL or send header `X-API-KEY: [key]` to access API (see examples).

## Examples
|Action|URL|Example|
|---|---|---|
|Get list of groups by group's `name`|/groups?id_field=name|[Link](https://api.webuntis.dk/api/groups?id_field=name&api_key=b4be51b712295d7e9dd122239a1826eb3d176a3d)|
|Get group's `untis_id`, `start`, `end`, `longname`|/groups/[group_name]?id_field=name|[Link](https://api.webuntis.dk/api/groups/opbwu17fint?id_field=name&api_key=b4be51b712295d7e9dd122239a1826eb3d176a3d)|
|Get list of lessons by lesson's `untis_id`|/groups/[group_untis_id]/lessons|[Link](https://api.webuntis.dk/api/groups/2353/lessons?api_key=b4be51b712295d7e9dd122239a1826eb3d176a3d)|
|Get lesson's subject/teacher/location `untis_id` and `start`, `end`|/lessons/[lesson_untis_id]|[Link](https://api.webuntis.dk/api/lessons/671683?api_key=b4be51b712295d7e9dd122239a1826eb3d176a3d)|
|Get subject's `name`, `longname`|/subjects/[subject_untis_id]|[Link](https://api.webuntis.dk/api/subjects/3521?api_key=b4be51b712295d7e9dd122239a1826eb3d176a3d)|
|Get teacher's `name`, `longname`, `forename`, `email`|/teachers/[teacher_untis_id]|[Link](https://api.webuntis.dk/api/teachers/162?api_key=b4be51b712295d7e9dd122239a1826eb3d176a3d)|
|Get location's `name`, `longname`|/locations/[location_untis_id]|[Link](https://api.webuntis.dk/api/locations/427?api_key=b4be51b712295d7e9dd122239a1826eb3d176a3d)|