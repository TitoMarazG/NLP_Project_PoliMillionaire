# NLP Project – Poli-Millionaire Quiz Bot

Group project for the **Natural Language Processing** course at **Politecnico di Milano** (A.Y. 2025/26).

This repository contains an autonomous agent that plays the online quiz **"Who Wants to Be a Poli-Millionaire"**. Given a question and four options (A–D), delivered either as **text** or **speech**, the bot decides on a single letter and submits it through the game API. A wrong answer ends the game; answering **15 questions in a row** wins the round.

## 1. High-level architecture

Every question flows through the same three-stage pipeline — **route → retrieve/compute → answer** — but the middle stage differs depending on the topic:

- A single **4-bit quantized LLM** is the shared reasoning backbone for all branches.
- A **Whisper** model handles speech-to-text for the audio variant of the game.
- A **cross-encoder** re-ranks retrieved news articles for the current-events branch.

The `answer_question()` router inspects the competition id and dispatches the question to one of three branches:

| Competition id | Branch |
| --- | --- |
| 3 | Maths |
| 5 | Current News |
| default | Trivia |

## 2. Notebook structure

### Setup
A single setup cell installs all dependencies (`bitsandbytes`, `wikipedia`, `ddgs`, `sentence-transformers`, `feedparser`, `SymPy`, Whisper audio libraries), mounts Google Drive, and imports/logs into the provided `MillionaireClient` API package.

The backbone LLM is loaded in **4-bit NF4 quantization** via a `BitsAndBytesConfig`, allowing a 7–8B parameter model to fit on a Colab T4 GPU. `MODEL_NAME` is the single knob used to swap and benchmark different backbones. A HuggingFace text-generation pipeline and a `whisper-medium` ASR pipeline are also built here, and `generate_outputs()` wraps the LLM behind a simple system/user-message interface used across every branch.

### Retrieval
Two independent retrieval stacks are implemented:

- **Trivia:** `extract_search_query()` cleans a question into a short search query, which feeds three interchangeable retrievers:
  - `retrieve_wikipedia_context()`
  - `retrieve_web_context()` (DuckDuckGo via `ddgs`, with an LLM-generated summary)
  - `retrieve_hybrid_context()` (combines both of the above)
- **News:** `gnews_search()` queries Google News RSS (which supplies a real publication date per article). `retrieve_news_context()` merges two parallel searches, re-ranks the hits with the cross-encoder plus a `_date_boost()` that favors articles dated close to the question, then fetches the top articles and scores their best passages.

## 3. The three answering branches

### Trivia (RAG)
`answer_trivia_with_mode()` is the parametrized core, supporting four modes: `llm_raw`, `wiki`, `web`, and `hybrid`. It retrieves a context block, builds a prompt with `build_rag_prompt()`, and parses the final letter with `parse_answer()`. The live bot is pinned to the best-performing mode, `hybrid`.

### Maths (PAL – Program-Aided Language model)
`generate_math_code()` asks the LLM to write a self-contained Python script that prints its result; `execute_math_code()` runs it in a subprocess. `try_numeric_match()` then matches the printed output to one of the four options via numeric, symbolic (SymPy), boolean, percentage, or number-word comparison. Only if that fails does a **few-shot** LLM decider, `_llm_decide_answer()`, pick the letter. `answer_math_question()` orchestrates the whole flow with retries, error feedback, and a time budget.

### News (live RAG)
`answer_news_question()` extracts a date and keywords from the question, calls `retrieve_news_context()`, builds a news-aware prompt (with a special numeric mode for figure-based questions), and produces a single letter. If the model hedges (produces a "non-answer"), it retries once with a stricter prompt. No-rerank and raw-LLM variants also exist purely so the evaluation suite can isolate the value added by re-ranking.

## 4. Game loop, logging, and evaluation

`play_game()` (and its speech counterpart, `play_speech_game()`, which adds Whisper transcription) drive a full game: formatting the options, calling the router, submitting the answer, and stopping at the first wrong answer.

`GameLogger` accumulates one row per question — model, level, question, chosen letter, correctness, timing, branch — and appends each run to an Excel file.

The final section of the notebook is an **ablation study**. For every topic, the bot is built up one component at a time:

- **Trivia:** raw → wiki → web → hybrid
- **Maths:** raw → zero-shot → few-shot
- **News:** raw → no-rerank → rerank

Many games are played per configuration through `run_strategy_eval()`, and three metrics are reported:

- `avg_consecutive_correct` – average streak length
- `millionaire_rate` – fraction of games reaching 15/15
- `avg_response_time_s` – average time to answer

The evaluation draws a box plot per topic, repeats the best mode in speech, and writes the results via `build_final_evaluation()` to `final_evaluation.xlsx`. This file — produced once per backbone — is the artifact that a companion comparison notebook uses to line up results across different underlying LLMs.

## 5. Key functions at a glance

| Function | Role in the pipeline |
| --- | --- |
| `answer_question()` | Router: reads the competition id and dispatches to the math (id 3), news (id 5), or default trivia branch; returns a single letter A/B/C/D. |
| `generate_outputs()` | Thin wrapper around the HuggingFace text-generation pipeline; takes a system + user message and returns the model's text. Used by every branch. |
| `extract_search_query()` | Turns a quiz question into a clean, short search query (drops dates and boilerplate noise) before retrieval. |
| `retrieve_hybrid_context()` | Trivia RAG: merges a Wikipedia summary with summarized live web-search snippets into one context block (wiki-only and web-only variants also available). |
| `retrieve_news_context()` | News RAG: dual Google-News-RSS search → merge by URL → cross-encoder re-rank + date boost → fetch and passage-score the top articles. |
| `answer_news_question()` | Runs the news pipeline, builds a date-aware prompt, gets one letter, and retries with a stricter prompt if the model hedges. |
| `generate_math_code()` / `execute_math_code()` | PAL core: the LLM writes a self-contained Python script; it is run in a subprocess and its printed output captured (with error feedback for retries). |
| `try_numeric_match()` | Matches the script output to an option by numeric, symbolic (SymPy), boolean, percentage, or number-word comparison before any LLM fallback. |
| `answer_math_question()` | Orchestrates code generation → execution → numeric matching → few-shot LLM decider, under retry and time-budget guards. |
| `parse_answer()` | Extracts the final A/B/C/D letter from free-form model output via regex, defaulting to A if nothing is found. |
| `GameLogger` / `play_game()` | Drives one game, logs one row per question, and appends the run to an Excel file; `play_speech_game()` adds Whisper transcription. |
| `run_strategy_eval()` / `build_final_evaluation()` | Evaluation harness: plays many games per (topic, mode) and aggregates the results into `final_evaluation.xlsx`, the file compared across backbones. |

## Tech stack

- **LLM backbone:** 4-bit NF4 quantized 7–8B model (swappable via `MODEL_NAME`), loaded with `bitsandbytes`
- **Speech-to-text:** `whisper-medium`
- **Re-ranking:** `sentence-transformers` cross-encoder
- **Retrieval:** `wikipedia`, `ddgs` (DuckDuckGo), Google News RSS via `feedparser`
- **Math reasoning:** Program-Aided Language model (PAL) approach with `SymPy` for symbolic verification
- **Logging & evaluation:** Excel-based run logs and box-plot ablation reports
- **Environment:** Google Colab (T4 GPU), Google Drive for storage

## Getting started

1. Open the main notebook in Google Colab.
2. Mount your Google Drive when prompted and ensure the `MillionaireClient` API package is available.
3. Set `MODEL_NAME` to the backbone LLM you want to benchmark.
4. Run the setup cells to install dependencies and load the models.
5. Run `play_game()` (or `play_speech_game()` for the audio variant) to play a live round, or run the evaluation section to reproduce the ablation study and generate `final_evaluation.xlsx`.

## Authors

Group project developed for the Natural Language Processing course, Politecnico di Milano, A.Y. 2025/26.
