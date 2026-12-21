# AI Engineering 2026 – Homework (Fer)

| Lecture | Content |
|---|---|
| [01](lectures/01/answer.md) | Plain LLM and token counts — Basic level (same question 3 times, 2 models) |
| [02](lectures/02/answer.md) | LoRA format tuning — Implementation level (own FAQ topic: fictional evacuation drill) |
| [03](lectures/03/answer.md) | AI agent — Implementation level (`save_learning_log` with approval) |
| [04](lectures/04/answer.md) | Evaluation and LLM-as-a-Judge — Basic level (changed the judge model) |
| [05](lectures/05/answer.md) | RAG over the lecture materials — Basic level (changed RAG_TOP_K from 5 to 2) |
| [06](lectures/06/answer.md) | MCP servers — Implementation level (make_quiz published over MCP, return vs raise) |
| [07](lectures/07/answer.md) | Deploy to AWS — Implementation level (Bedrock chat with Terraform, model change and rollback) |
| [08](lectures/08/answer.md) | Quality gate and MLflow runs — Implementation level (cited pages must be retrieved) |
| [09](lectures/09/answer.md) | Error analysis of Quri — Basic level (12 questions, ○7 △3 ×2, failures classified) |

Files for lecture 02:
- `lectures/02/answer.md` – assignment write-up (level, data changes, results, reflection)
- `lectures/02/lora_format_tuning_tarea_implementacion.ipynb` – notebook with my own dataset
- `lectures/02/results/` – `result.json`, `eval_before.json`, `eval_after.json` from my Colab (T4) run

Lecture 03 uses the course code. My changes are in `app/tools.py`, `app/agent.py` and `tests/test_learning_log.py`.
