# CutMax3 — development note, not a submission

This branch records a 3-round CutMax tried on top of the summed-V Decode-8 plan.
It is not a speedrun submission and it does not change
[PR #83](https://github.com/gladia-research-group/perseus/pull/83).

The schedule keeps rounds 0, 1, and 4 of the 5-round record: `p = [9, 3, 7]`.
The final-sum normalizer was refit on the 275 calibration windows only.
Stage 13 was recaptured under those constants and replanned from the same
stage-12 exit as the 4-round plan. Blocks 0–12 were byte-identical to
`gpt2_decode_python_n32sp_kc16r_gnabd7_z5_vsum_cm4`. The new stage 13 had
8 bootstraps (4 placed, 4 deliberate) against that plan's 9, and exit level 44.

## Development timing

Same boot, same GPU (RTX PRO 6000 Blackwell), public dev prompts 0–9, 2026-12-17.
Harness score mean:

- 3-round: 0.898312 s/token, argmax 160/160
- 4-round: 0.906921 s/token, argmax 158/160

Faster on 9 of the 10 prompts, about 1.010×. These are not official times.
The raw runs are in `dev_logs/`. The constants are in
[configs.json](../../../python/perseus/configs/model/approximation/gpt2_base_n32_kc16r_cmfl_lhs2_mflp_gn_ab_cm3/configs.json)
and `cutmax.json`.

## Measured plan

To use this development variant, pass `--plan bootstrap_placements/wk_cm3`
to the Decode-8 server. The [plan metadata](../../../bootstrap_placements/wk_cm3/PLAN_CMD.txt)
was reconstructed from the base runtime settings and the three-round
configuration. The default `DECODE_PLAN` remains the four-round plan.

All 15 placement JSON files match the SHA-256 hashes from the timing host.
The only difference from the four-round placements is
[block 13](../../../bootstrap_placements/wk_cm3/block_13_placement.json)
(SHA-256 `cbe56b503fe300c5ecf557408106c28230f52c1651877f97c6720edfb3048c07`).
