## Tables

- User
- Lesson
- Genre
- Room
- Chat_message

適宜追加する。

## Details

id, created_at, updated_at は除く。

### User

deviseによるカラム以外。

|Field|Type|
|:--:|:--:|
|position|int|
|nickname|varchar|
|age|int|
|avatar|varchar|

### Lesson
|Field|Type|
|:--:|:--:|
|title|varchar|
|description|text|
|thumbnail|varchar|
|coach_id|int|
|genre_id|int|

### Genre
|Field|Type|
|:--:|:--:|
|name|varchar|

### Room
|Field|Type|
|:--:|:--:|
|start_date|date|
|finish_date|date|
|student_id|int|
|lesson_id|int|


### Chat_message
|Field|Type|
|:--:|:--:|
|room_id|int|
|talker_id|int|
|message|text|
|message_type|int|
