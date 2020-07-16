## 必要なAPI

### フィード
`新着`
GET
https://qiita.com/api/v2/items
`フォロー中`
GET
https://qiita.com/api/v2/users/:user_id/items?page=1&per_page=20
`ストック済み`
GET
https://qiita.com/api/v2/users/:user_id/stocks?page=1&per_page=20

### 検索
`ワード検索`
GET
https://qiita.com/api/v2/items?query=検索ワード名?page=1&per_page=20
`タグ検索`
GET
https://qiita.com/api/v2/tags/検索タグ名/items?page=1&per_page=20

### プロフィール
`フォローリスト`
https://qiita.com/api/v2/users/ユーザー名/followees?page=1&per_page=20

`フォロワーリスト`
GET
https://qiita.com/api/v2/users/ユーザー名/followers?page=1&per_page=20

`ユーザーの記事一覧`
GET
https://qiita.com/api/v2/users/:user_id/items?page=1&per_page=20

`ストック`
GET
https://qiita.com/api/v2/users/:user_id/stocks?page=1&per_page=20

`タグ一覧`
GET
https://qiita.com/api/v2/users/ユーザー名/following_tags?page=1&per_page=20

## 認証系
`アクセストークン取得`
https://qiita.com/api/v2/access_tokens

＊認証系はやりながら行う

## 動作系
`コメント`
POST
https://qiita.com/api/v2/items/記事ID/imported_comments HTTP/1.1
Content-Type: application/json
Host: api.example.com

{
  "body": "# Example",
  "user_id": "yaotti",
  "created_at": "2000-01-01T00:00:00+00:00",
  "updated_at": "2000-01-01T00:00:00+00:00"
}

`タグをフォロー`
PUT
https://qiita.com/api/v2/tags/タグ名/following

`タグのフォローを外す`
DELETE
https://qiita.com/api/v2/tags/タグ名/following (URLは上記と同じ)

`ユーザーをフォロー`
PUT
https://qiita.com/api/v2/users/ユーザー名/following

`ユーザーのフォローを外す`
DELETE
https://qiita.com/api/v2/users/ユーザー名/following (URLは上記と同じ)

`投稿をストック`
PUT
https://qiita.com/api/v2/items/記事ID/stock

`投稿のストックを外す`
DELETE
https://qiita.com/api/v2/items/記事ID/stock (URLは上記と同じ)

`いいね追加`
PUT
https://qiita.com/api/v2/items/記事ID/likes

`いいねを削除`
DELETE
https://qiita.com/api/v2/items/記事ID/likes (URLは上記と同じ)