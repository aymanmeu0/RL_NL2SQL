# RL_NL2SQL

Teaching a language model to write better SQL with **reinforcement learning**.

The model reads a question in plain English and writes a SQL query. The query is run on a real database, and the model is rewarded when the result is correct.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aymanmeu0/RL_NL2SQL/blob/main/RL_NL2SQL.ipynb)

> **Note:** this is a proof of concept. Because of limited compute (a single Colab T4 GPU), the model was trained for only 50 steps. The goal is to show the full RL pipeline working from start to finish, not to reach the best accuracy. The project is still under development.

## The idea

Two SQL queries can look different and both be correct. Instead of comparing the text of a query with one reference answer, this project checks what the query **returns**.

```mermaid
flowchart LR
    A[Question + table schema] --> B[Qwen2.5-Coder]
    B --> C[SQL query]
    C --> D[(SQLite database)]
    D --> E{Same result as the correct SQL?}
    E -- Yes --> F[Reward by level: 1, 2 or 3]
    E -- No --> G[Reward = 0]
    E -- SQL error --> P[Punishment by level]
    F --> H[Update the model]
    G --> H
    P --> H
    H --> B
```

## Reinforcement learning setup

| RL concept | In this project |
|---|---|
| **Agent** | Qwen2.5-Coder-1.5B-Instruct |
| **State** | The question and the table schema |
| **Action** | The SQL query the model writes |
| **Environment** | A Gymnasium environment that runs the query on a read-only SQLite database |
| **Reward** | Depends on the result and the level of the question |

| Result | Easy | Medium | Hard |
|---|---|---|---|
| Correct | 1 | 2 | 3 |
| Runs, but wrong | 0 | 0 | 0 |
| Breaks with an error | -1 | -0.5 | -0.25 |

The level comes from a simple rule: more than one `SELECT` is hard, a `JOIN` or `GROUP BY` is medium, and everything else is easy.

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

## What the notebook does

1. **Demo:** the full idea on a tiny database with five easy questions.
2. **Spider:** 150 questions (50 easy, 50 medium, 50 hard) with their real databases, and training with GRPO and LoRA.
3. **Test:** the total reward before and after training.

## Results

Trained for 50 steps, about 13 minutes on a T4. The score is the total reward.

| Test | Before | After |
|---|---|---|
| 10 questions from the training set | 0.5 | 0.5 |
| 30 new questions, not used in training (best possible: 60) | 37.5 | 37.5 |

The pipeline works, but this short training did not change the score.

## Next steps

- [x] Use harder questions from the Spider dataset
- [x] Train with GRPO (Group Relative Policy Optimization)
- [x] Compare the score before and after training
- [ ] Train for more steps on more questions
- [ ] Reward balance and reward size
- [ ] Sparse vs dense reward
- [ ] An algorithm for building the best environment

## Getting started

1. Open the notebook with the **Open in Colab** button above.
2. Choose **Runtime → Change runtime type → T4 GPU**.
3. Run the cells from top to bottom.

The first run downloads the model, which is about 3 GB, and the Spider databases. No API key is needed.

## Tech stack

- **Model:** [Qwen2.5-Coder-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct)
- **Training:** TRL (GRPO) and PEFT (LoRA)
- **Model loading:** Hugging Face Transformers
- **Dataset:** [Spider](https://yale-lily.github.io/spider), from [this copy](https://huggingface.co/datasets/EuricoGVP/spider_sql_complete) with the databases included
- **Database:** SQLite
- **RL environment tools:** Gymnasium
- **Compute:** Google Colab with a T4 GPU

## Author

**Ayman Alhalabi**: [@aymanmeu0](https://github.com/aymanmeu0)
