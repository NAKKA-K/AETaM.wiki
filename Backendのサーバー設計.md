# DB設計

### Users(プレイヤー)
- id (primary key, autoincrement)
- name (varchar(16))
- password (varchar(16))

### Statuses(キャラクタステータス)
- user_id (foreign key(Users) )
- name (varchar(16))
- obesity (integer)
- serious (真面目⇔不真面目)
- hot (熱血⇔クール)
- strong (強気⇔弱気)
- kind (優しい⇔冷徹)



# API
レスポンスを明記していない項目はステータスコードでvalid、invalidを返す(300番台)

## 画像アップロード
[POST]
```
/api/images
```

## 言葉アップロード
[POST]
```
/api/words

{
  “word”: “”
}
```

## ステータス(GETの数字部分はuser_id)
[GET]
```
/api/statuses/1

レスポンス:
{
  “user_id”: 1,
  “name”: “”,
  “obesity”: 0,
  ...
}
```

## ログイン
[POST]
```
/api/login

{
  “name”: “”,
  “password”: “”
}

レスポンス:
{
  “user”: {
    “id”: 1,
    “name”: “”
  },
  “status”: {
    “user_id”: 1
    “name”: “”,
    “obesity”: 0,
    ...
  }
}
```

## ユーザ作成
[POST]
```
/api/signup

{
  “name”: “”,
  “password”: “”
}

レスポンス:
{
  "user": {
    “id”: 1,
    “name”: “”
  },
  "status": {
    “user_id”: 1
    “name”: “”,
    “obesity”: 0,
    ...
  }
}

```