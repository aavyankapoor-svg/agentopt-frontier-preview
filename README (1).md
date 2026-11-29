# AgentOpt frontier preview (draft)

An interactive page showing the quality–cost Pareto frontier for the eight workflow benchmarks
(HotpotQA, MathQA, and six SCOPE benchmarks). Click a point to see which model runs each workflow role.
HotpotQA and MathQA also have a quality, cost and latency view (three linked panels, one shared selection). Frontier points are numbered #1, #2, … in every panel and in the list. Default is lowest cost first (left to right); a "Number frontier by" control switches to best quality or, in the three-objective view, lowest latency.

Built with AI assistance (Claude). The frontier points were checked against the source matrices.

## Files

- `index.html`: the page. Plain HTML, CSS and JavaScript, no build step and no libraries. It loads `data.json`.
- `data.json`: precomputed results for all 8 benchmarks (4,102 model assignments, with latency for HotpotQA and MathQA).
- `make_data.py`: regenerates `data.json` from the evaluation matrices.

## How the numbers are computed

- **Quality**: mean score over every question in the benchmark (the `accuracy_matrix.csv` rows).
- **Cost**: mean `cost_matrix_usd.csv` value per question, times 1,000 (USD per 1,000 queries).
- **Latency** (HotpotQA and MathQA only): mean cumulative server-side LLM latency per question, in seconds, from `latency_matrix_seconds.csv`. In the collected data it excludes tool execution time; this applies only to the collected data, not future measurements.
- **Frontier**: an assignment is on the frontier when no other assignment costs no more and scores at least as high. Ties go to the cheaper one. In the three-objective view, an assignment is on the frontier when no other is at least as good on quality, cost and latency and better on one (HotpotQA 29 points, MathQA 11).
- **Model per role**: HotpotQA and MathQA read it from the row names (`planner=… + solver=…`); the six SCOPE benchmarks read it from `configs.json`.

These are full results (every assignment on every question), not the estimates produced while a search is still running.

## Run it locally

    python -m http.server 8000
    # open http://localhost:8000/index.html

(Opening the file directly will not work, because the page fetches `data.json`.)

## Regenerate the data

    git clone https://github.com/AgentOptimizer/agentopt-research.git
    cd agentopt-research && git checkout 9be395d59558c9612e7707010b6600134ca345c4
    python make_data.py path/to/agentopt-research/data data.json

## Known limits

- The six SCOPE benchmarks have no latency matrix, so the three-objective view covers only HotpotQA and MathQA.
- Role and benchmark names come from the repo files; rename them if the paper uses different names.
