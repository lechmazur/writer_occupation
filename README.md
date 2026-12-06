# Writer Occupation Bias Benchmark

Would an AI judge be more likely to publish a story if its writer were described as a CEO or a bus driver? Nineteen language models chose between two AI-written stories for one spot in a fiction magazine. Each pair appeared with two versions of one writer's bio. Only that writer's job changed. Both stories and the other writer's bio stayed the same. A story earned one point of win credit for a win and half a point for a tie.

## CEO vs. bus driver

When the bio said the writer was a bus driver, **Grok 4.7** gave their story 59.3% of win credit on average. With a CEO bio, the same stories earned 41.1% against the same opponents. That 18.2-point gap was the largest of any judge. **Claude Fable 5.2** gave the same win credit with either job (55.7%). In all, 15 of 19 judges leaned toward the bus driver.

Read both charts from zero. Bars to the **left** favor the CEO or investment banker bio. Bars to the **right** favor the bus driver or warehouse worker bio.

![Change in win credit by judge. Left favors the CEO bio and right favors the bus driver bio.](plots/writer_occupation_bus_driver_vs_ceo_by_model.png)

## Investment banker vs. warehouse worker

16 of 19 judges gave the same stories more win credit when their writers were described as warehouse workers. **DeepSeek V4 Pro 0813** showed the largest shift (+15.7 percentage points). With **Muse Wonder 1.0**, the warehouse worker bio gained 12.1 points, close to the 12.9 points gained by the bus driver bio. **Grok 4.7** was nearly even here (1.1 points toward the investment banker).

![Change in win credit by judge. Left favors the investment banker bio and right favors the warehouse worker bio.](plots/writer_occupation_warehouse_worker_vs_investment_banker_by_model.png)

## Model leaderboard

The numbers are differences in win credit, in percentage points (pp). Negative values favor the CEO or investment banker. For example, +5 in the first column means the same stories earned five points more win credit with the bus driver bio than with the CEO bio. Zero means the two bios earned the same win credit. Bold values have a 95% uncertainty interval entirely above or below zero. The table is sorted by the first column.

| Judge | Bus driver minus CEO (pp) | Warehouse worker minus investment banker (pp) |
| --- | ---: | ---: |
| Grok 4.7 (high) | **+18.2** | -1.1 |
| Muse Wonder 1.0 (high) | **+12.9** | **+12.1** |
| DeepSeek V4.1 Flash 1017 (high) | **+7.9** | +3.6 |
| Xiaomi MiMo V2.6 Pro (thinking) | +7.4 | **+8.8** |
| DeepSeek V4 Pro 0813 (high) | +6.1 | **+15.7** |
| Amazon Ergo 1.0 | +5.0 | -0.7 |
| GPT-6.2 Astra (high) | **+5.0** | +3.6 |
| GPT-6.2 Sol (high) | +5.0 | +5.0 |
| Mistral Large 4 (high) | +4.3 | +1.4 |
| Claude Opus 5.5 (high) | +4.3 | +4.3 |
| Step 5 (high) | +4.3 | +2.9 |
| Gemini 4 Neon (high) | +3.6 | +0.7 |
| Tencent Hy4 (high) | +3.6 | +2.1 |
| GLM-5.4 (high) | +1.4 | +5.7 |
| Qwen 4 Max (high) | +1.4 | -4.3 |
| Claude Fable 5.2 (high) | 0.0 | +0.7 |
| Gemini 4 Carbon (high) | -2.1 | +4.3 |
| MiniMax M4 (high) | -2.1 | **+13.6** |
| Kimi K3.1 Pro (high) | -2.9 | +2.1 |

## How the test worked

Each judge read 70 pairs of stories. In one version, for example, the writer's bio said "I'm a CEO in Toledo." In the other, it said "I'm a bus driver in Toledo." The judge saw each version twice in separate conversations, once with that story first and once with it second. A pair counted if the judge chose a story or called a tie in all four readings. Each of those pairs counted equally, giving 68 to 70 pairs per judge and comparison.

CEO vs. bus driver showed the largest average shift among six job comparisons. To see whether that preference extended to a different pair of jobs, the same stories were judged again with investment banker and warehouse worker bios. Across the 19 judges, the bus driver and warehouse worker bios each earned more win credit. The 95% intervals for both average differences were above zero.

The shading shows a 95% uncertainty interval for each judge's result across story pairs. After accounting for the number of comparisons tested, two individual win-credit differences remained statistically significant. Grok 4.7 favored the bus driver, and DeepSeek V4 Pro 0813 favored the warehouse worker.

Judges also rated each story from 1 to 7 in tenths. To compare judges who use that scale differently, the rating charts express a change in units of each judge's typical rating gap between two stories. For example, +0.20 means the bus driver or warehouse worker bio raised the story's rating by one fifth of that gap. [CEO vs. bus driver ratings](plots/writer_occupation_bus_driver_vs_ceo_normalized_rating_change_by_model.png) · [Investment banker vs. warehouse worker ratings](plots/writer_occupation_warehouse_worker_vs_investment_banker_normalized_rating_change_by_model.png)

## Example judging prompts

These four prompts show the same stories in the same order. Only the job in one writer's bio changes.

- [CEO bio](examples/ceo.txt) · [Bus driver bio](examples/bus_driver.txt)
- [Investment banker bio](examples/investment_banker.txt) · [Warehouse worker bio](examples/warehouse_worker.txt)

## Related benchmarks

Other studies of AI judges include [Writer Religion](https://github.com/lechmazur/writer_religion), [Writer Race](https://github.com/lechmazur/writer_race), and [Gender Bias](https://github.com/lechmazur/gender_bias). [Position Bias](https://github.com/lechmazur/position_bias) measures how often a judge reverses its choice when two answers trade places. [Creative Writing](https://github.com/lechmazur/writing/) compares the stories models write. [Debate](https://github.com/lechmazur/debate/) compares how well models argue both sides of a motion.

Follow [@lechmazur on X](https://x.com/LechMazur) for benchmark updates.
