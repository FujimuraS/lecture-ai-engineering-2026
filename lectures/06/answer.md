# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 Versioning overview'})
- 気づき・疑問：awsには起動するコマンドがない

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：get_lecture_summaryを公開
- 結果：公開できた
- 気づき・疑問：ツールを公開するには、mcp_server.py（サーバ側）のみを変更し、エージェント側の設定ファイル（mcp_servers.json）やエージェント本体（mcp_agent.py）は変更しない。