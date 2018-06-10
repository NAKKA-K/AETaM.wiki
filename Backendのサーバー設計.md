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
### [POST]
URL: `/api/images`

未定(実装方法が不明)

## 言葉アップロード
### [POST]
URL: `/api/words`

- POSTデータ

| Key | Type | Required |
:---:|:---:|:---:
| word | string | true |
| ACCESS_KEY | string | true |

- StatusCode

| Code | Status |
:---:|:---:
| 200 | 成功 |
| 400 | 失敗 |

- レスポンスJSON

| Key | Type | Required | Default
:---:|:---:|:---:|:---:
| errors | strings | true | 空配列 |


## ステータス
### [GET]
URL: `/api/statuses`

- GETデータ

| Key | Type | Required |
:---:|:---:|:---:
| user_id | integer | true |
| ACCESS_KEY | string | true |

- StatusCode

| Code | Status |
:---:|:---:
| 200 | 成功 |
| 400 | 失敗 |

- レスポンスJSON

| Key | Type | Required | Default
:---:|:---:|:---:|:---:
| user_id | integer | false |  |
| name | string | false |  |
| obesity | integer | false | 0 |
| serious | integer | false | 0 |
| hot | integer | false | 0 |
| strong | integer | false | 0 |
| kind | integer | false | 0 |
| errors | strings | true | 空配列 |

## ログイン
### [POST]
URL: `/api/login`

- POSTデータ

| Key | Type | Required |
:---:|:---:|:---:
| name | string | true |
| password | string | true |
| ACCESS_KEY | string | true |

- StatusCode

| Code | Status |
:---:|:---:
| 200 | 成功 |
| 400 | 認証失敗 |

- レスポンスJSON

| Key | Type | Required | Default
:---:|:---:|:---:|:---:
| user | json | false |  |

|| Key | Type | Required | Default
:---:|:---:|:---:|:---:|:---:
|| id | integer | false |  |
|| name | string | false |  |

| Key | Type | Required | Default
:---:|:---:|:---:|:---:
| status | json | false |  |

|| Key | Type | Required | Default
:---:|:---:|:---:|:---:|:---:
|| user_id | integer | false |  |
|| name | string | false |  |
|| obesity | integer | false |  |
|| serious | integer | false |  |
|| hot | integer | false |  |
|| strong | integer | false |  |
|| kind | integer | false |  |

| Key | Type | Required | Default
:---:|:---:|:---:|:---:
errors | strings | true | 空配列 |

```
例:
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
  },
  errors: [
    "",
    ...
  ]
}
```

## ユーザ作成
### [POST]
URL: `/api/signup`

- POSTデータ

| Key | Type | Required |
:---:|:---:|:---:
| name | string | true |
| password | string | true |

- StatusCode

| Code | Status |
:---:|:---:
| 200 | 成功 |
| 400 | 作成失敗 |

- レスポンスJSON

| Key | Type | Required | Default
:---:|:---:|:---:|:---:
| user | json | false |  |

|| Key | Type | Required | Default
:---:|:---:|:---:|:---:|:---:
|| id | integer | false |  |
|| name | string | false |  |
|| ACCESS_KEY | string | false |  |

| Key | Type | Required | Default
:---:|:---:|:---:|:---:
| status | json | false |  |

|| Key | Type | Required | Default
:---:|:---:|:---:|:---:|:---:
|| user_id | integer | false |  |
|| name | string | false |  |
|| obesity | integer | false |  |
|| serious | integer | false |  |
|| hot | integer | false |  |
|| strong | integer | false |  |
|| kind | integer | false |  |

| Key | Type | Required | Default
:---:|:---:|:---:|:---:
errors | strings | true | 空配列 |
