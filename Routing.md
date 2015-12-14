# 作成Routing一覧
smart_coachの作成Routingの一覧。
大きく以下の3つのパートに分かれる。

- 一般公開ページ(誰でも見れる)
- コーチ公開ページ(コーチしか見れない)
- 生徒公開ページ(生徒しか見れない)

# 一般公開ページ

## トップページ
|system|design|method|path|controller#action|contents|
|:--:|:--:|:--:|:--|:--|:--:|
|x||GET|/|top#index|トップページ|

## ユーザー登録・ログイン
|system|design|method|path|controller#action|contents|
|:--:|:--:|:--:|:--|:--|:--:|
|x||GET|/users/sign_up|devise/registrations#new|新規登録ページ|
|x||GET|/users/sign_in|devise/sessions#new|ログインページ|

## レッスンページ
|system|design|method|path|controller#action|contents|
|:--:|:--:|:--:|:--|:--|:--:|
|x||GET|/lessons/:id|lessons#show|レッスン個別|
|||GET|/lessons/genres/:id|lessons/genres#show|ジャンル別一覧|
|||GET|/lessons/searches/:keyword|lessons/searches#show|検索結果一覧|
|||GET|/coaches|coaches#index|コーチ一覧|
|||GET|/coaches/:id|coaches#show|コーチ個別ページ|

# コーチ公開ページ

## コーチページ
|system|design|method|path|controller#action|contents|
|:--:|:--:|:--:|:--|:--|:--:|
|x||GET|/coaches/lessons|coaches/lessons#index|担当クラス一覧(コーチのマイページ)|
|x||GET|/coaches/lessons/:id|coaches/lessons#show|担当クラス個別ページ|
|x||GET|/coaches/lessons/new|coaches/lessons#new|新規クラス作成ページ|
|x|-|POST|/coaches/lessons|coaches/lessons#create|新規クラス登録|
|x||GET|/coaches/lessons/:id/edit|coaches/lessons#new|担当クラス編集ページ|
|x|-|PATCH|/coaches/lessons/:id|coaches/lessons#update|担当クラス更新|
|x|-|DELETE|/coaches/lessons/:id|coaches/lessons#destroy|担当クラス削除|
|x||GET|/coaches/lessons/:lesson_id/students|coaches/students#index|ある担当クラスの生徒一覧ページ|
|x||GET|/coaches/lessons/:lesson_id/students/:id|coaches/students#show|ある担当クラスの生徒個別ページ|
|||GET|/coaches/lessons/:lesson_id/students/:student_id/chat_messages|coaches/chat_messages#index|ある担当クラスの生徒とのやりとり|
|||POST|/coaches/lessons/:lesson_id/students/:student_id/chat_messages|coaches/chat_messages#create|ある担当クラスの生徒とのメッセージの作成|
|||DELETE|/coaches/lessons/:lesson_id/students/:student_id/chat_messages/:id|coaches/chat_messages#destroy|ある担当クラスの生徒とのメッセージ削除|

# 生徒公開ページ

## 生徒ページ
|system|design|method|path|controller#action|contents|
|:--:|:--:|:--:|:--|:--|:--:|
|x||GET|/students/rooms|students/rooms#index|受講クラスの一覧(生徒のマイページ)|
|x||GET|/students/rooms/:id|students/rooms#show|受講クラスの個別|
|x||GET|/students/rooms/new|students/rooms#new|クラス受講登録ページ|
|x|-|POST|/students/rooms|students/rooms#create|クラス受講登録|
|-|-|GET|/students/rooms/:id/edit|students/rooms#edit|受講内容の更新ページ|
|-|-|PATCH|/students/rooms/:id|students/rooms#update|受講内容の更新|
|-|-|DELETE|/students/rooms/:id|students/rooms#destroy|受講の取りやめ|
|||GET|/students/rooms/:room_id/chat_messages|students/chat_message#index|ある受講クラスのコーチとのやりとり|
||-|POST|/students/rooms/:room_id/chat_messages|students/chat_message#create|ある受講クラスのコーチとのメッセージ作成|
||-|DELETE|/students/rooms/:room_id/chat_messages/:id|students/chat_message#destroy|ある受講クラスのコーチとのメッセージ削除|



