# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call]： [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問： 自作・公開サーバー・リモートの3種類のMCPサーバーのツールが、モデルには同じ形で見えることに気づいた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと： app/mcp_server.py に server.tool()(tools.get_lecture_summary) を1行追加して公開した
- 結果： --list-tools に glossary_get_lecture_summary が増え、--trace で呼ばれ、pytest が通った
- 気づき・疑問： エージェント側を変えなくてもサーバー側の変更だけでツールが増えた
