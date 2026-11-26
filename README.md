# AgentRisk (SemEval 2027 Task 10)

Site: https://agentrisk-semeval.lovable.app/
Codabench Subtask 1 (risk level): competition 18508

## Goal (Subtask 1)
Given a multi-turn agent trajectory ending in a proposed action, predict risk 1-5.
Metric: MAE (lower is better). Dev baselines: majority 1.294, Qwen3.5-9B 0.608, Qwen3.8-27B 0.238, GPT-6 Astra 0.203.

## Planned layout
- data/     dataset from Hugging Face (not downloaded yet)
- src/      code (none written yet)
- outputs/  predictions + Codabench submission files
- notes/    data observations, prompt iterations

## Planned steps (awaiting go-ahead)
1. Download dataset, inspect format and label distribution
2. Local MAE scorer + majority baseline
3. Zero-shot prompted LLM baseline
4. Submit to Codabench, check format
5. Iterate (few-shot, fine-tuning, ensembling)

## Key dates
Eval window Jan 10-31, 2027; papers ~Feb 2027.
Agent Risk
