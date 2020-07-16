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

