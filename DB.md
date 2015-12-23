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
|user_type|int|
|nickname|varchar|
|avatar|varchar|
|introduce|text|
|age|int|
|belong|varchar|
|faecbook|varchar|
|twitter|varchar|

### Lesson
|Field|Type|
|:--:|:--:|
|title|varchar|
|thumbnail|varchar|
|coach_id|int|
|genre_id|int|
|start_day|date|
|month|int|
|shift_minutes|int|
|student_sum|int|
|desc-goal|text|
|desc-who|text|
|desc-what|text|
|desc-other|text|

### Genre
|Field|Type|
|:--:|:--:|
|name|varchar|
|color|varchar|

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
