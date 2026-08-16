LINE Messaging API SDK for Python
=================================

|PyPI version|

Python 向け LINE Messaging API の SDK です。

はじめに
------------
LINE Messaging API SDK for Python を使うと、Messaging API でボットを作りやすくなります。数分でサンプルボットを動かせます。

Python 3.10 以上が必要です。インストールは ``pip install line-bot-sdk`` です。Webhook の署名検証、返信・プッシュ、リッチメニューなどは ``linebot.v3`` が現行です。2.x の ``linebot`` モジュールは互換維持のみです。

ドキュメント
-------------

公式 API ドキュメント:

English: https://developers.line.biz/en/docs/messaging-api/overview/

Japanese: https://developers.line.biz/ja/docs/messaging-api/overview/

必要環境
------------

-  Python >= 3.10

インストール
------------

::

    $ pip install line-bot-sdk

概要
--------

使い方:

.. code:: python

    from flask import Flask, request, abort

    from linebot.v3 import (
        WebhookHandler
    )
    from linebot.v3.exceptions import (
        InvalidSignatureError
    )
    from linebot.v3.messaging import (
        Configuration,
        ApiClient,
        MessagingApi,
        ReplyMessageRequest,
        TextMessage
    )
    from linebot.v3.webhooks import (
        MessageEvent,
        TextMessageContent
    )

    app = Flask(__name__)

    configuration = Configuration(access_token='YOUR_CHANNEL_ACCESS_TOKEN')
    handler = WebhookHandler('YOUR_CHANNEL_SECRET')


    @app.route("/callback", methods=['POST'])
    def callback():
        # X-Line-Signature ヘッダを取得
        signature = request.headers['X-Line-Signature']

        # リクエストボディをテキストで取得
        body = request.get_data(as_text=True)
        app.logger.info("Request body: " + body)

        # Webhook ボディを処理
        try:
            handler.handle(body, signature)
        except InvalidSignatureError:
            app.logger.info("Invalid signature. Please check your channel access token/channel secret.")
            abort(400)

        return 'OK'


    @handler.add(MessageEvent, message=TextMessageContent)
    def handle_message(event):
        with ApiClient(configuration) as api_client:
            line_bot_api = MessagingApi(api_client)
            line_bot_api.reply_message_with_http_info(
                ReplyMessageRequest(
                    reply_token=event.reply_token,
                    messages=[TextMessage(text=event.message.text)]
                )
            )

    if __name__ == "__main__":
        app.run()

API
---

`linebot/v3/messaging/docs <linebot/v3/messaging/docs/MessagingApi.md>`__ を参照してください。その他は ``linebot/v3/<feature>/docs/*.md`` にあります。


Webhook
-------

WebhookParser
~~~~~~~~~~~~~

※ WebhookParser を使えます

\_\_init\_\_(self, channel\_secret, skip\_signature\_verification=lambda: False)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code:: python

    parser = linebot.v3.WebhookParser('YOUR_CHANNEL_SECRET')

    # or with skip_signature_verification option
    parser = linebot.v3.WebhookParser(
        'YOUR_CHANNEL_SECRET',
        skip_signature_verification=lambda: False

parse(self, body, signature, as_payload=False)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Webhook ボディをパースし、Event のリスト、または WebhookPayload（as_payload による）を返します。
署名が一致しない場合は ``InvalidSignatureError`` を送出します。

.. code:: python

    events = parser.parse(body, signature)

    for event in events:
        do_something(event)

.. code:: python

    payload = parser.parse(body, signature, as_payload=True)

    for event in payload.events:
        do_something(payload.event, payload.destination)

WebhookHandler
~~~~~~~~~~~~~~

※ WebhookHandler を使えます

\_\_init\_\_(self, channel\_secret, skip\_signature\_verification=lambda: False)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code:: python

    handler = linebot.v3.WebhookHandler('YOUR_CHANNEL_SECRET')

    # or with skip_signature_verification option
    handler = linebot.v3.WebhookHandler(
        'YOUR_CHANNEL_SECRET',
        skip_signature_verification=lambda: False

handle(self, body, signature)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

デコレータ `add <#add-self-event-message-none>`__ と `default <#default-self>`__ で登録した **ハンドラ** で Webhook を処理します。
署名が一致しない場合は ``InvalidSignatureError`` を送出します。

.. code:: python

    handler.handle(body, signature)

add(self, event, message=None)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

このデコレータで **ハンドラ** メソッドを追加します。

.. code:: python

    @handler.add(MessageEvent, message=TextMessage)
    def handle_message(event):
        line_bot_api.reply_message(
            ReplyMessageRequest(
                reply_token=event.reply_token,
                messages=[TextMessage(text=event.message.text)]
            )
        )

イベントが MessageEvent で、event.message が TextMessage のとき、このハンドラが呼ばれます。

.. code:: python

    @handler.add(MessageEvent)
    def handle_message(event, destination):
        # do something

ハンドラの引数が 2 つ以上なら、Webhook の destination が第 2 引数になります。

.. code:: python

    @handler.add(FollowEvent)
    def handle_follow():
        # do something

引数が 0 個なら、引数なしで呼ばれます。

default(self)
^^^^^^^^^^^^^

このデコレータでデフォルト **ハンドラ** を設定します。

.. code:: python

    @handler.default()
    def default(event):
        print(event)

該当イベント用のハンドラが無いとき、このデフォルトが呼ばれます。

WebhookPayload
~~~~~~~~~~~~~~~

https://developers.line.biz/en/reference/messaging-api/#request-body

- WebhookPayload
    - destination
    - events: list[`Event`]

Webhook イベントオブジェクト
~~~~~~~~~~~~~~~~~~~~

https://developers.line.biz/en/reference/messaging-api/#webhook-event-objects


ヒント
-----

サンプル
~~~~~~~~

`aiohttp-echo <examples/aiohttp-echo>`__
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

非同期処理のエコーボット例です。

`fastapi-echo <examples/fastapi-echo>`__
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

`FastAPI <https://fastapi.tiangolo.com/>`__ を使ったエコーボット例です。


`flask-echo <examples/flask-echo>`__
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

`Flask <http://flask.pocoo.org/>`__ を使ったエコーボット例です。

`flask-kitchensink <examples/flask-kitchensink>`__
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

`Flask <http://flask.pocoo.org/>`__ を使った機能一式のサンプルです。


`rich-menu <examples/rich-menu>`__
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

リッチメニュー切り替えスクリプトです。

`simple-server-echo <examples/simple-server-echo>`__
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

`wsgiref.simple\_server <https://docs.python.org/3/library/wsgiref.html>`__
を使ったエコーボット例です。


FlexMessage や RichMenu を JSON からデシリアライズする
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

各モデルに ``from_json`` があります。JSON を指定モデルにデシリアライズします。
`Flex Message Simulator <https://developers.line.biz/console/fx/>`__ で作った JSON を送れます。

.. code:: python

    bubble_string = """{ type:"bubble", ... }"""
    message = FlexMessage(alt_text="hello", contents=FlexContainer.from_json(bubble_string))
    line_bot_api.reply_message(
        ReplyMessageRequest(
            reply_token=event.reply_token,
            messages=[message]
        )
    )

x-line-request-id ヘッダとエラーメッセージの取り方
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

いくつかの API 応答から ``x-line-request-id`` を保存したい場合は、``~_with_http_info`` を使います。ヘッダとステータスを取れます。
``x-line-accepted-request-id`` や ``content-type`` も同様です。

.. code:: python

    response = line_bot_api.reply_message_with_http_info(
        ReplyMessageRequest(
            reply_token=event.reply_token,
            messages=[TextMessage(text='see application log')]
        )
    )
    app.logger.info("Got response with http status code: " + str(response.status_code))
    app.logger.info("Got x-line-request-id: " + response.headers['x-line-request-id'])
    app.logger.info("Got response with http body: " + str(response.data))

``MessagingApi`` では ``ApiException`` からエラー本文を取れます。クライアントごとに例外クラスがあります。

.. code:: python

    from linebot.v3.messaging import ApiException, ErrorResponse
    try:
        line_bot_api.reply_message_with_http_info(
            ReplyMessageRequest(
                reply_token='invalid-reply-token',
                messages=[TextMessage(text='see application log')]
            )
        )
    except ApiException as e:
        app.logger.info("Got response with http status code: " + str(e.status))
        app.logger.info("Got x-line-request-id: " + e.headers['x-line-request-id'])
        app.logger.info("Got response with http body: " + str(ErrorResponse.from_json(e.body)))

エラー応答の ``x-line-accepted-request-id`` は ``e.headers['x-line-accepted-request-id']`` です。


ヘルプとメディア
--------------
FAQ: https://developers.line.biz/en/faq/

News: https://developers.line.biz/en/news/

バージョニング
----------
セマンティックバージョニングに従います。

- `semver.org <https://semver.org/>`_ を参照

ただし、公開済み機能が事業都合で完全に使えなくなった場合は、パッチリリースで変更することがあります。

バージョン 3.x
-----------
SDK チームは OpenAPI 仕様からコードを生成しています。 https://github.com/line/line-openapi

そのため 3.x は 2.x と互換ではありません。今後の API 変更に素早く追従できます。

今後保守するのは ``linebot.v3`` のみです。最新機能を使うなら、2.x の ``linebot`` も使えますが、段階的に ``linebot.v3`` へ移すことを推奨します。

``linebot`` モジュールは更新しませんが、2.x は引き続き使えます。2.x / 3.x へのプルリクエストも歓迎します。


非推奨警告を抑える
------------------------------------
古いライブラリ（``version < 3.x``）のまま ``3.x`` を使うと、次のような警告が出ます。

::

  LineBotSdkDeprecatedIn30: Call to deprecated method get_bot_info. (Use 'from linebot.v3.messaging import MessagingApi' and 'MessagingApi(...).get_bot_info(...)' instead. See https://github.com/line/line-bot-sdk-python/blob/master/README.rst for more details.) -- Deprecated since version 3.0.0.


うるさい場合は次のように抑制できます。


.. code:: python

    import warnings
    from linebot import LineBotSdkDeprecatedIn30

    ## your code here
    ...

    if __name__ == '__main__':
        warnings.filterwarnings("ignore", category=LineBotSdkDeprecatedIn30)


貢献
------------
貢献する前に `CONTRIBUTING <CONTRIBUTING.md>`__ を確認してください。

.. |PyPI version| image:: https://badge.fury.io/py/line-bot-sdk.svg
   :target: https://badge.fury.io/py/line-bot-sdk

ライセンス
--------

::

    Copyright (C) 2016 NANA

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
