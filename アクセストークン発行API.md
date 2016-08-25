## アクセストークン発行API

端末ユーザーを作成し、アクセストークンを発行するAPI。

アプリがアクセストークンを有しない時、
またはアクセストークンが有効期限を過ぎた場合は必ずアクセスしてください。

###エンドポイント
/auth/token

###パラメータ

|キー|必須|概要|備考|
|---|---|---|---|
|uuid|◯|端末ID||

###レスポンス

|キー|型|説明|備考|
| -------  | :---: | :----: | --- |
|token|string|各APIにリクエストするためのトークン||

###レスポンス例

```json
{
    "status": "OK",
    "code": 200,
    "gmt": 1446034543,
    "user": {
        "user_id": "27cf88ed0fd75fe170e925f1c77e78f9",
    },
    "result": {
        "token": "JPLlU3Ya2dbf-cCJbdmnGpG4D3TXBVjtR5QyIo4IPHexpgcr5sbkzQRAk8p0jKda"
    }
}
```
