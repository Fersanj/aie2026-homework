# 第8回 解答

## 演習

- STEP 1〜3 の判定（合格／不合格）：STEP 1 合格、STEP 2 不合格（3 件とも「出典」と「根拠の回」が ✗）、STEP 3 合格
  - STEP 1: 指示 `b922c00126d0`、合格率 1.00、出典付与率 1.00、モデル応答 2.33、時間 平均 8.7 秒・中央値 5.3 秒・最大 15.8 秒
  - STEP 2: 指示 `f5b3ae3f5037`、合格率 0.00、出典付与率 0.00、モデル応答 2.00。`uv run pytest -q` は 31 passed のまま。ゲートの終了コードは 1
  - STEP 3: 指示 `b922c00126d0` に戻り、合格率 1.00、出典付与率 1.00
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：Between STEP 1 and STEP 2 the only condition that changed was `instructions_sha` (`b922c00126d0` → `f5b3ae3f5037`). Search still ran in all 3 cases with no errors, so retrieval was fine. The answers still named the lecture (「第1回講義資料によると…」), but without the 「第N回・PDF p.N」 format, so the citation rule and the expected-lecture rule failed. The cause is the deleted instruction line, not the search.
- 気づき・疑問：
  - The tests could not see this. They use TestModel with fixed answers, so 31 tests passed while the real answers lost their citations. The gate's stage 1 caught it.
  - In all runs the gate showed 「ベースラインから変わったもの: 行動（ツール）」 even without my changes. That is because my agent also has `make_quiz` and `save_learning_log` from lecture 3, so `tools_sha` differs from the course baseline. The gate still compared quality correctly, but a baseline should be made from my own agent.
  - Time changed a lot between runs with the same code (STEP 1 max 15.8 s, STEP 3 max 10.0 s, baseline average 2.6 s). Looking at median and max, not only the average, was useful.

## 宿題

- 取り組んだレベル：実装
- やったこと：
  - In `app/gate.py` I added a regex `CITED_PAGES` that reads every 「第N回・PDF p.N」 citation, including several pages in one citation (「第2回・PDF p.51, p.52」), and returns them as `(lecture, page)` pairs.
  - In `check_answer` I added the rule `"cited_pages_retrieved": cited_pages <= retrieved`: every cited page must be a page that the search returned in that question. I added `"cited_pages_retrieved": "出典のページ"` to `CHECK_NAMES`.
  - I added `test_cited_pages_must_be_retrieved` to `tests/test_gate.py` (p.52 ✓, p.51+p.52 ✓, p.99 ✗, p.52+p.99 ✗, wrong lecture ✗).
- 結果：
  - `check_answer('固定します（第2回・PDF p.52）', …, {(2, 52)})` → `'cited_pages_retrieved': True`
  - `check_answer('固定します（第2回・PDF p.99）', …, {(2, 52)})` → `'cited_pages_retrieved': False`
  - `uv run pytest -q`: 32 passed.
  - `app.gate --name ルールを追加`: all 3 regression cases pass with the new rule (出典のページ ✓), pass rate 1.00, citation rate 1.00.
  - Logs: `lectures/08/runs/`.
- 気づき・疑問：
  - The old citation rule only checks that a citation exists. The new rule also catches a page number the model made up, without calling an LLM.
  - If an answer has no citation at all, the new rule passes (an empty set is inside any set). That case is already caught by the 「出典」 rule, so I did not count it twice.
  - The rule only checks that the page was retrieved, not that the page really supports the sentence. That still needs a human or an LLM judge (lecture 4).
