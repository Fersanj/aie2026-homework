# 第6回 解答

## 演習

- STEP 1 のツールの名前：`glossary_search_glossary` (1 tool, from `[server] glossary: コマンドで起動（uv run python -m app.mcp_server）`)
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})` (2 model calls, 5,383 / 141 tokens)
- STEP 3 の [tool call]：
  - `[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
  - `[tool call]   glossary_search_glossary({'query': 'MCP'})`
  - 3 model calls, 10,298 / 172 tokens
- STEP 4 の [tool call]：
  - `[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})`
  - `[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets overview'})`
  - `[tool call]   glossary_search_glossary({'query': 'S3'})` → 用語集に「S3」は見つかりませんでした
  - 4 model calls, 15,959 / 176 tokens
- 気づき・疑問：
  - With all three servers the model sees 7 tools: `glossary_search_glossary`, `fetch_fetch` and 5 `aws_aws___*` tools. I only changed `app/mcp_servers.json`; the agent code stayed the same.
  - In STEP 3 and 4 the model also called the glossary even though the question was about a web page or AWS. The instructions say to check the glossary before answering about terms, so it does it every time. That adds one model call and more tokens. For S3 the glossary had nothing, so that call was wasted.
  - In STEP 4 the model searched AWS twice (first in Japanese, then in English) before answering. The second search gave the page it needed.
  - Every tool and its arguments go to the model together, so more servers means more input tokens even before the model does anything (STEP 2: 5,383 tokens with 1 tool; STEP 4: 15,959 with 7 tools and 4 calls).

## 宿題

- 取り組んだレベル：実装
- やったこと：
  - Published `make_quiz` (my tool from lecture 3) in `app/mcp_server.py` with one line: `server.tool()(tools.make_quiz)`. The agent side (`app/mcp_servers.json`, `app/mcp_agent.py`) did not change.
  - Changed the out-of-range message in `make_quiz` (`app/tools.py`) to say which lectures exist: `Lecture 99 has no glossary terms. Choose one of these lectures: 1, 2, 3, 4, 6.`
  - To compare, I temporarily changed the same line to `raise ValueError(...)` with the same text, ran the same question, and then changed it back to `return`.
- 結果：
  - `--list-tools` now shows `glossary_make_quiz` next to `glossary_search_glossary`. `uv run pytest -q`: 24 passed.
  - 「第2回のクイズを作って」: `[tool call] glossary_make_quiz({'lecture': 2})` → it returned a question about 過学習 and the model asked it.
  - 「第99回のクイズを作って」 with `return`:
    - `[tool return] glossary_make_quiz -> Lecture 99 has no glossary terms. Choose one of these lectures: 1, 2, 3, 4, 6.`
    - The model told the user that lecture 99 is not in the glossary and listed the lectures that are, asking to choose one.
  - The same question with `raise`:
    - `[tool error]  glossary_make_quiz -> Error executing tool make_quiz`
    - My message (and the list of lectures) did not reach the model. It only got "Error executing tool make_quiz". The model guessed that lecture 99 does not exist and asked for a lecture number or a term like LoRA or RAG, but it could not say which lectures exist.
  - Logs: `lectures/06/runs/`.
- 気づき・疑問：
  - Through MCP, a `return` message reaches the model as it is, but an exception becomes a generic error. If I want the model to help the user fix the input, the useful information has to be in a `return` (or in the error text, if the server is set to pass it on).
  - The list of lectures comes from the glossary data, so it stays correct when the glossary changes. Lecture 5 is missing from the list because the glossary has no lecture-5 terms.
