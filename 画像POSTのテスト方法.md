# 必要なもの
- Postman(RESTAPIをテストするためのアプリ)
- テスト用の画像
- base64でエンコードできる環境(ネットのツールでも良い)

# 手順
1. テスト用の画像をbase64でエンコードする(結果のbyte列は保存しておく)
2. プロジェクトのbackend-aetamのディレクトリに移動して、manage.pyをpythonで実行する(サーバーが起動される)
3. [postman]()を使用して、エンコードした画像を送信する(データ構造はバックエンド仕様を確認)
4. 挙動を確かめる

[postman](https://qiita.com/yokurin/items/8f5bc0b41f6dd3d13fed)