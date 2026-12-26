# RL_NL2SQL

Teaching a language model to write better SQL with **reinforcement learning**.

The model reads a question in plain English and writes a SQL query. The query is run on a real database, and the model is rewarded when the result is correct.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aymanmeu0/RL_NL2SQL/blob/main/RL_NL2SQL.ipynb)

> **Note:** this project is under development. The demo works, but the model has not been trained yet. More advanced methods will be added later.

## The idea

Two SQL queries can look different and both be correct. Instead of comparing the text of a query with one reference answer, this project checks what the query **returns**.

```mermaid
flowchart LR
    A[Question + table schema] --> B[Qwen2.5-Coder]
    B --> C[SQL query]
    C --> D[(SQLite database)]
    D --> E{Same result as the correct SQL?}
    E -- Yes --> F[Reward = 1]
    E -- No --> G[Reward = 0]
    F --> H[Update the model]
    G --> H
    H --> B
```

## Reinforcement learning setup

| RL concept | In this project |
|---|---|
| **Agent** | Qwen2.5-Coder-1.5B-Instruct |
| **State** | The question and the table schema |
| **Action** | The SQL query the model writes |
| **Environment** | A SQLite database that runs the query |
| **Reward** | 1 if the result is correct, otherwise 0 |

## Example

**Question**

```text
How many users are older than 30?
```

**Schema**

```sql
CREATE TABLE users (id INTEGER, name TEXT, age INTEGER)
```

**A correct query**

```sql
SELECT COUNT(*) FROM users WHERE age > 30;
```

## What works now

The notebook is a small demo of the full idea, without Spider:

- Qwen reads a question and writes a SQL query.
- A Gymnasium environment runs the query on a read-only SQLite database.
- The reward is 1 if the result is correct, otherwise 0.
- Before training, Qwen scored 1.0 over 10 rounds on five easy questions. They are too easy to learn from.

## Next steps

- [ ] Use harder questions from the Spider dataset
- [ ] Reward balance
- [ ] Reward size
- [ ] Sparse vs dense reward
- [ ] An algorithm for building the best environment
- [ ] Train with GRPO (Group Relative Policy Optimization)
- [ ] Compare accuracy before and after training

## Getting started

1. Open the notebook with the **Open in Colab** button above.
2. Choose **Runtime → Change runtime type → T4 GPU**.
3. Run the cells from top to bottom.

The first run downloads the model, which is about 3 GB. No API key is needed.

## Tech stack

- **Model:** [Qwen2.5-Coder-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct)
- **Model loading:** Hugging Face Transformers
- **Database:** SQLite
- **RL environment tools:** Gymnasium
- **Compute:** Google Colab with a T4 GPU

## Author

**Ayman Alhalabi**: [@aymanmeu0](https://github.com/aymanmeu0)
