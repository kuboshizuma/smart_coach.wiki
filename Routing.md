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
|||GET|/|top#index|トップページ|

## ユーザー登録・ログイン
|system|design|method|path|controller#action|contents|
|:--:|:--:|:--:|:--|:--|:--:|
|||GET|/users/sign_up|devise/registrations#new|新規登録ページ|
|||GET|/users/sign_in|devise/sessions#new|ログインページ|

## レッスンページ
|system|design|method|path|controller#action|contents|
|:--:|:--:|:--:|:--|:--|:--:|
|||GET|/lessons/:id|lessons#show|レッスン個別|
|||GET|/lessons/genres/:id|lessons/genres#index|ジャンル別一覧|
|||GET|/lessons/searches/:keyword|lessons/searches#index|検索結果一覧|
|||GET|/coaches|coaches#index|コーチ一覧|
|||GET|/coaches/:id|coaches#show|コーチ個別ページ|

# コーチ公開ページ

## コーチページ
|system|design|method|path|controller#action|contents|
|:--:|:--:|:--:|:--|:--|:--:|
|||GET|/coaches/lessons|coaches/lessons#index|担当クラス一覧(コーチのマイページ)|
|||GET|/coaches/lessons/:id|coaches/lessons#show|担当クラス個別ページ|
|||GET|/coaches/lessons/new|coaches/lessons#new|新規クラス作成ページ|
|||POST|/coaches/lessons|coaches/lessons#create|新規クラス登録|
|||GET|/coaches/lessons/:id/edit|coaches/lessons#new|担当クラス編集ページ|
|||PATCH|/coaches/lessons/:id|coaches/lessons#update|担当クラス更新|
|||DELETE|/coaches/lessons/:id|coaches/lessons#destroy|担当クラス削除|
|||GET|/coaches/lessons/:lesson_id/students|coaches/lessons/students#index|ある担当クラスの生徒一覧ページ|
|||GET|/coaches/lessons/:lesson_id/students/:id|coaches/lessons/students#show|ある担当クラスの生徒個別ページ|
|||GET|/coaches/lessons/:lesson_id/students/:id/chat_messages|coaches/lessons/students/chat_messages#index|ある担当クラスの生徒とのやりとり|

# 生徒公開ページ

## 生徒ページ
|system|design|method|path|controller#action|contents|
|:--:|:--:|:--:|:--|:--|:--:|
|||GET|/students/classes|students/classes#index|受講クラスの一覧(生徒のマイページ)|
|||GET|/students/classes/:id|students/classes#show|受講クラスの個別|
|||GET|/students/classes/new|students/classes#new|クラス受講登録ページ|
|||POST|/students/classes|students/classes#create|クラス受講登録|
|||GET|/students/classes/:id/edit|students/classes#edit|受講内容の更新ページ|
|||PATCH|/students/classes/:id|students/classes#update|受講内容の更新|
|||DELETE|/students/classes/:id|students/classes#destroy|受講の取りやめ|
|||GET|/students/classes/:id/chat_messages|students/classes/chat_message#index|ある受講クラスのコーチとのやりとり|



