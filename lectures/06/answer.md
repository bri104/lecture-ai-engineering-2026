# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_aws___search_documentation({'search_phrase': 'Versioning configuration Amazon S3 developer guide', 'topics': ['general']})
- 気づき・疑問：
  - STEP4でaws_aws___search_documentationが2回呼ばれていた。search_phraseが1回目は日本語であり、2回目は英語であった。1回目のtool returnではAmazon S3全般に関する内容が返ってきており、2回目のtool returnでバージョニングに該当するページが返ってきているようであった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：作成済みのmake_quizをmcp_server.pyで公開するため、server.tool()(tools.make_quiz)をapp/mcp_server.pyへ追記
- 結果：
  - `uv run python -m app.mcp_agent --trace "第2回のクイズを作って" `の実行結果
  > [tools] MCP サーバー（app/mcp_servers.json）
  > 第2回の用語クイズをお出しします！
  > 
  > **【第2回 クイズ】**
  > Q. 「QLoRA」とはどのような手法でしょうか？
  > 
  > （考えてみてくださいね！分からなくなったら第2回の内容や関連する用語を一緒に確認しましょう。）
  > 
  > ---
  > 関連する回：第2回
  > 
  > --- trace ---  
  > [tool call]   glossary_make_quiz({'lecture': 2})  
  > [tool return] glossary_make_quiz -> {"question": "「QLoRA」の意味は？", "answer": "ベースモデルの重みを4ビットなどに量子化してメモリを節約したうえで、LoRAで学習する手法。より大きなモデルを小さなGPUで扱える。本講座の第2回演習ではモデル…  
  > [usage] 入力 5,695 tokens / 出力 84 tokens / モデル応答 2 回  

  - `uv run python -m app.mcp_agent --trace "第99回のクイズを作って" `の実行結果
  > [tools] MCP サーバー（app/mcp_servers.json）
  > 第99回の用語や内容は用語集に登録されていません。講座の対象外か、まだ扱われていない回である可能性があります。
  > 
  > ほかの回（例: 第1回〜第15回など）のクイズ作成や、用語の検索であれば対応できますので、ご希望の回や用語をお知らせください！
  > 
  > --- trace ---  
  > [tool call]   glossary_make_quiz({'lecture': 99})  
  > [tool return] glossary_make_quiz -> {"question": "", "answer": "第99回の用語は用語集にありません。"}…  
  > [usage] 入力 5,626 tokens / 出力 87 tokens / モデル応答 2 回  

- 気づき・疑問：
  - ツールのMCPサーバーへの追加が簡単に行え、さらにエージェント用に作成したツールをそのまま使えることに驚いた。
  - 実装の進め方に「例外（raise）にした場合は、[tool error] の行に出ます。」とあったが、raiseとなる質問を作ることができなかった。