# 第9回 解答

## 使った環境

- 使った環境：Quri（quri.omnicamp.us）、講座 aie-2026 のチャット。1 問ごとに新しいスレッドで送りました（前の会話が影響しないように）
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=`）：— （Quri なのでトレースは見られません。判定は回答と「引用元」の数から書きました）
- 正解の確かめ方：講座リポジトリの `lectures/0N/problem.md`（各回の演習・宿題の手順）を開いて、回答と突き合わせました

## 質問と判定

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 | 第1回の宿題の基礎レベルでは、何をすればよいですか？ | △ | Model and temperature are right, but it drops "the same question **3 times each**" and says change the model **and** the temperature (the material says model **or** temperature). |
| 2 | 第2回の演習は、どの環境で行いますか？Codespaces を使いますか？ | × | Says "yes, Codespaces" with the usual fork → Codespaces steps. The material says lecture 2 is done in Google Colab (T4) and Codespaces is **not** used. The generic workflow won over the lecture-specific fact. |
| 3 | 第3回の宿題の実装レベルで作るツールの名前は？保存の前に何を挟みますか？ | ○ | `save_learning_log`, and a user approval step before saving (human-in-the-loop). It does not name `requires_approval=True`, but the answer is correct. 1 source. |
| 4 | 第4回の演習では、評価セット何件に、いくつの基準でラベルを付けますか？ | ○ | 10 items, 4 criteria. Short and exact. |
| 5 | 第5回の演習で比べる、講義資料を取得する方法をすべて挙げてください。 | ○ | Full-context input (9 documents, 438 pages), vector search, Tree, Graph, and the note that only full-context covers all 9 documents while the others use lectures 1–3 (214 pages). Matches the material. |
| 6 | 第6回の宿題の基礎レベルで、MCP サーバーに追加するツールの名前と、書き換えるファイルは？ | ○ | `get_lecture_summary`, only `app/mcp_server.py`, line `server.tool()(tools.get_lecture_summary)`. Same as the material. |
| 7 | 第7回で作った AWS のリソースを片付けるときの手順とコマンドを教えてください。 | △ | The order is right (`terraform plan -destroy` → `terraform destroy` → delete the state bucket). But the directory is a placeholder (`cd path/to/your/project`) instead of `simplechat/terraform`, the course script `./simplechat/scripts/delete-state-bucket.sh` is missing (it suggests `aws s3 rb --force` instead), and it adds many checks that are not in the material (NAT Gateway, RDS, tagging API…) without saying they are general knowledge. |
| 8 | 第8回の宿題の基礎レベルで使う予備のモデルは何ですか？ゲートを何回まわしますか？ | ○ | `gemini-3.1-flash-lite`, 3 runs, no code change. Correct. |
| 9 | 第3回と第5回の演習の違いは何ですか？ | ○ | Lecture 3 = agent with tools and `--trace`; lecture 5 = how to retrieve material and pass it as context (RAG), also time and tokens. Good cross-lecture answer. 3 sources. |
| 10 | 第9回の宿題の締切はいつまでですか？ | ○ | 21 Dec 2026 17:00 JST. Consistent with "1 week from the lecture day" in `lectures/09/problem.md`; the exact hour comes from the cited source, which I could not open myself. |
| 11 | 演習用のブランチを開始時点のコードから作り直したいときのコマンドは？ | × | The repository URL is wrong (`lecture-ai-engineering-2026-fr.git`; the real one is `lecture-ai-engineering-2026.git`), so the `git fetch` would fail. `git branch -D` is not in the materials and is not marked as a supplement. It also calls the lec08 example "lecture 9". |
| 12 | どの場合に宿題が完了になりますか？ | △ | Correct core: any one level (基礎・実装・発展) completes the homework, plus what to write in `answer.md`. But the last sentence says to work on all three, which contradicts the first sentence. |

- 原因がありそうなところ（一言）：The search usually finds the right lecture. The failures are in the **answer** step: when the material gives only part of a procedure, the model fills the gaps with general knowledge (or a wrong URL) and does not label it, and for "which environment" it prefers the course-wide workflow over the lecture-specific line.
- 失敗の分類と件数（12 問中 ○ 7・△ 3・× 2）：

| 分類 | 件数 | 質問 |
|---|---|---|
| A. 教材にない手順・コマンドを、補足と明記せずに混ぜる（URL の誤りを含む） | 2（△1・×1） | #7, #11 |
| B. 講座共通の流れを優先し、その回だけの事実を外す | 1（×1） | #2 |
| C. 教材の条件・回数を落とす | 1（△1） | #1 |
| D. 結論が前半と矛盾する | 1（△1） | #12 |

## 変更と前後の比較

<!-- 基礎のため、変更は入れていません。 -->

- 変えた 1 か所：—（基礎）

## 宿題

- 取り組んだレベル：基礎
- 仮説（実装・発展）：—
- 結果：12 questions on Quri, judged against `lectures/0N/problem.md`: ○ 7, △ 3, × 2. The most frequent and most serious category is A (commands or steps that are not in the materials, mixed in without a label): it appeared in the two procedure questions (#7, #11), and in #11 it makes the command fail.
- 気づき・疑問：
  - Simple fact questions (names, numbers, one file) were all ○. Problems appeared in procedures and in questions where a course-wide rule and a lecture-specific rule differ.
  - Category A is exactly what the STEP 3 prompt change targets ("label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement"). It would be my first choice for the implementation level, with #7 and #11 as the cases and #6 as the ○ control question.
  - On Quri I cannot see the trace, so for #11 I cannot tell whether the wrong URL was in a retrieved chunk or made up by the model. That is the next thing I would check with open-quri.
  - I read the answers through the browser's automatic translation; I checked code blocks (commands, URLs) in their original form.
