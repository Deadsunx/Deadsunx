### Oumar Tirera

Third-year B.Tech Computer Engineering student (AI & ML specialisation) at
Sharda University, graduating in 2028. Looking for a Summer 2027 software engineering
internship.

I'm interested in forecasting and calibration — whether a model's stated
confidence survives contact with reality — and in agentic systems. I'd rather
prove a claim with a test or an eval than with a demo. I build with AI coding
agents, mainly Claude Code, and check what they produce with tests, evals and CI.

**[Hindsight](https://github.com/Deadsunx/hindsight)** is where most of that
goes: six falsifiable forecasts a day, committed to public git *before the
outcome exists*, then scored against a hand-written rule, a coin flip and the
base rate. No lookahead is enforced by a test that corrupts every future day in
the archive and demands the features come out byte-identical — it caught a
feature reading two days ahead of itself.
[Live scoreboard →](https://hindsight-deadsunx.vercel.app/)

**[Kora](https://github.com/Deadsunx/kora)** is retrieval-augmented question
answering over French-language African business law (OHADA). The deliverable is
an ablation table, not a chatbot: a cross-encoder reranker lifted recall@5 from
0.735 to 0.815, and a QLoRA fine-tune was rejected after the evals showed it had
learned to echo article openings.
[Technical report →](https://deadsunx.github.io/kora/)

**[Ai-travel-Agent](https://github.com/Deadsunx/Ai-travel-Agent)** is a
LangGraph multi-agent trip planner — supervisor, parallel specialists and a
critic — benchmarked against a deterministic pipeline (15/16 vs 13/16 on golden
queries), over FastAPI, Postgres and Redis, with 129 offline tests in CI.

Also running **[daily-ephemeris](https://github.com/Deadsunx/daily-ephemeris)**,
a dataset that builds itself from four public APIs on a schedule.

📫 oumartambatirera@gmail.com · [LinkedIn](https://www.linkedin.com/in/oumar-tirera-5a7a7b16b)
