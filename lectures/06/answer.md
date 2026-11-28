# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})

- STEP 4 の [tool call]：
    - [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
    - [tool call]   aws_aws___search_documentation({'search_phrase': '"Versioning" "Amazon S3" what is versioning', 'topics': ['general']})
    - [tool call]   glossary_search_glossary({'query': 'S3'})
- 気づき・疑問：AWSのMCPツールを使って、AWSの細かい仕様の部分まで知ることができた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyにsever.tool()(tools.get_lecture_summary)を書き足した。
- 結果：uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"
第2回では、「**ファインチューニングとLoRA**」をテーマに以下の内容を学びます。

* **事前学習とファインチューニングの違い・適した場面**: モデルに目的に合った出力形式や口調を身につけさせる方法や、不向きな場面（新しい事実の追加など）を学びます。
* **SFT（教師あり微調整）**: 入力と望ましい出力のペアを使った学習やデータの重要性を扱います。
* **PEFTとLoRAの考え方**: 全パラメータを更新せず、小さな低ランク行列だけを学習させることでメモリやコストを抑える仕組みを学びます。
* **演習（Google Colab）**: 小さなモデルを架空のFAQデータでLoRA学習させ、学習前後での出力の変化を体験します。

関連する回：第2回
- 気づき・疑問：ツールとしてモデルに提供することで定型的な作業を簡単に行えるようになる。
