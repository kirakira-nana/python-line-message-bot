# LINE Bot SDK for Python への貢献

時間を割いて貢献してくださり、ありがとうございます。
他のオープンソースと同様に、次のいずれかでも助かります。

- [issue tracker](https://github.com/line/line-bot-sdk-python/issues) でバグ報告や機能提案をする
- [issue tracker](https://github.com/line/line-bot-sdk-python/issues) で質問する（**この SDK に関することのみ**）
- [プルリクエスト](https://github.com/line/line-bot-sdk-python/pulls) を送る

## 開発

### 依存関係のインストール

開発・テスト用に `pip install -r requirements-dev.txt` を実行します。

### 構成

- `linebot`: 本体ライブラリ
- `tests`: テスト
- `examples`: ライブラリを使うサンプル
- `generator`: Python 用のカスタム OpenAPI ジェネレータ
- `tools`: 開発ツール
- `docs`: Sphinx 用ドキュメント

### OpenAPI テンプレートの編集

API クライアントのほとんどは [line-openapi](https://github.com/line/line-openapi) の YAML から OpenAPI Generator で生成されます。
`linebot/v3/` のほぼすべてを直接編集してはいけません。

生成コードを変えるときは、次のカスタムテンプレートを直します。

- `generator/src/main/resources/python-nextgen-custom-client/`

テンプレート変更後は `python generate-code.py` で再生成し、影響ファイルをすべてコミットしてください。しないと CI が失敗します。

変更時は、生成コードとの整合も確認してください。

### 単体テストの追加

単体テストは [pytest](https://pytest.org/) です。変更を検証するテストを適切なディレクトリに足してください。

バグ修正では次の流れを推奨します。

1. ライブラリを触る前にテストを書き、失敗することを確認する
2. ライブラリを直す
3. テストが通ることを確認する

### ローカルでの実行

プルリクエスト前に [examples](examples/) で変更を試せます。

### ローカルで CI 相当を回す

tox を使います。全テストと全バージョンの flake8 は `tox` です。

Python 3.10 だけなら `tox -e py3.10`

特定ファイルなら `tox -e py3.10 -- tests/test_webhook.py`

### ドキュメント

README.rst を編集したら、構文確認のため次を実行してください。

```
python -m readme_renderer README.rst
```

## 貢献者ライセンス契約

誤字修正を超える非自明な変更のプルリクエストでは、
[ICLA（個人向け貢献者ライセンス契約）](https://cla-assistant.io/line/line-bot-sdk-python) に署名してください。
CCLA（法人向け）が必要な場合は [連絡](mailto:dl_oss_dev@linecorp.com) してください。
