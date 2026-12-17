&nbsp;

```
====================================================================================================
BANGLA LLM COMPRESSION — FINAL RESULTS (corrected)
generated 2026-08-16 12:18   n_eval=500 per MCQ task
====================================================================================================

CORRECTIONS APPLIED SINCE THE FIRST REPORT
  1. The 4-task (BoolQ-excluded) bootstrap now genuinely excludes BoolQ.
     In the first report it silently recomputed the 5-task figure.
  2. The teacher is scored with the same BoolQ rule as every student arm,
     so capability-retention ratios compare like with like.
  3. KD target truncation is measured and reported as a limitation.

## 1. QUALITY — per task

                     arm  bangla_mmlu  csqa_bn  obqa_bn  piqa_bn  boolq_bn  xlsum_rougeL  math_em
          titulm3b__fp16        0.318    0.314   0.3320    0.584     0.606           NaN      NaN
           titulm1b__nf4        0.286    0.308   0.3239    0.552     0.624        0.0493   0.0600
  titulm1b__nf4_qlora_kd        0.294    0.296   0.3521    0.560     0.594        0.0602   0.0667
          titulm1b__fp16        0.294    0.300   0.3260    0.580     0.588        0.0735   0.0733
titulm1b__nf4_qlora_gold        0.308    0.298   0.3099    0.560     0.532        0.0439   0.0933
           llama1b__fp16        0.274    0.254   0.3038    0.544     0.600        0.0646   0.0467
   llama1b__nf4_qlora_kd        0.278    0.220   0.3078    0.566     0.528        0.0480   0.0867
 llama1b__nf4_qlora_gold        0.290    0.214   0.2897    0.546     0.540        0.0393   0.0867
            llama1b__nf4        0.290    0.206   0.2897    0.552     0.510        0.0531   0.0600

## 2. COMPOSITES

                     arm  mcq_mean  mcq_composite  mcq_composite_4task  task_score_minmax        boolq_rule  boolq_modal degenerate_tasks
          titulm3b__fp16    0.4308         0.1445               0.1276             0.9040 plain_hyan_na_raw        0.878                -
           titulm1b__nf4    0.4188         0.1267               0.0964             0.5062 plain_hyan_na_raw        0.748                -
  titulm1b__nf4_qlora_kd    0.4192         0.1246               0.1087             0.6379 plain_hyan_na_raw        0.854                -
          titulm1b__fp16    0.4176         0.1242               0.1112             0.7231 plain_hyan_na_raw        0.852                -
titulm1b__nf4_qlora_gold    0.4016         0.0927               0.0999             0.5251 plain_hyan_na_raw        0.936         boolq_bn
           llama1b__fp16    0.3952         0.0918               0.0648             0.3142 plain_hyan_na_raw        0.784                -
   llama1b__nf4_qlora_kd    0.3800         0.0655               0.0678             0.3330 plain_hyan_na_raw        0.928         boolq_bn
 llama1b__nf4_qlora_gold    0.3759         0.0592               0.0539             0.2299 plain_hyan_na_raw        0.880                -
            llama1b__nf4    0.3695         0.0476               0.0544             0.1789 plain_hyan_na_raw        0.994         boolq_bn

## 3. EFFICIENCY

                     arm  params_B  model_vram_gb  bits_per_param  peak_vram_gb  latency_s_64tok  throughput_tok_s  tokens_per_bangla_word  bangla_words_per_s
          titulm3b__fp16     3.213            NaN             NaN          8.20            3.459             18.50                    1.88                9.84
           titulm1b__nf4     1.236          1.202            7.78          2.71            2.739             23.37                    1.88               12.43
  titulm1b__nf4_qlora_kd     1.236            NaN             NaN          4.24            4.327             14.79                    1.88                7.87
          titulm1b__fp16     1.236          2.647           17.14          4.41            1.752             36.53                    1.88               19.43
titulm1b__nf4_qlora_gold     1.236            NaN             NaN          1.63            4.645             13.78                    1.88                7.33
           llama1b__fp16     1.236          2.473           16.01          4.17            1.565             40.89                    7.96                5.14
   llama1b__nf4_qlora_kd     1.236            NaN             NaN          2.07            4.427             14.46                    7.96                1.82
 llama1b__nf4_qlora_gold     1.236            NaN             NaN          2.07            4.078             15.70                    7.96                1.97
            llama1b__nf4     1.236          1.029            6.66          4.79            2.396             26.71                    7.96                3.36

## 4. TRAINING COST

                     arm                             supervision  n_train  optimizer_steps  supervised_tokens  mean_sup_tokens  trainable_params  trainable_pct  train_min  train_peak_vram_gb  adapter_mb  train_loss  dev_loss
  titulm1b__nf4_qlora_kd teacher:hishab/titulm-llama-3.2-3b-v2.0   2000.0            250.0           193165.0             96.6        11272192.0         0.9121       17.4                5.04        74.5      1.1358    3.2435
titulm1b__nf4_qlora_gold                              human_gold   2000.0            250.0           259139.0            129.6        11272192.0         0.9121       17.4               12.62        74.5      2.5670    2.6482
   llama1b__nf4_qlora_kd teacher:hishab/titulm-llama-3.2-3b-v2.0   2000.0            250.0           666014.0            333.0        11272192.0         0.9121       18.6               10.80        62.3      0.4403    0.8705
 llama1b__nf4_qlora_gold                              human_gold   2000.0            250.0           496035.0            248.0        11272192.0         0.9121       17.7                9.74        62.3      0.7344    0.7315

## 5. PROPOSAL METRICS

                     arm base_family           mode  mcq_mean  mcq_composite  task_score_minmax  bangla_gain_vs_nf4  abs_gain_vs_nf4  bangla_gain_vs_fp16  abs_gain_vs_fp16  retention_vs_teacher  retention_mcq_mean
           llama1b__fp16     llama1b           fp16    0.3952         0.0918             0.3142              0.9286           0.0442               0.0000            0.0000                0.6353              0.9174
            llama1b__nf4     llama1b            nf4    0.3695         0.0476             0.1789              0.0000           0.0000              -0.4815           -0.0442                0.3294              0.8577
 llama1b__nf4_qlora_gold     llama1b nf4_qlora_gold    0.3759         0.0592             0.2299              0.2437           0.0116              -0.3551           -0.0326                0.4097              0.8726
   llama1b__nf4_qlora_kd     llama1b   nf4_qlora_kd    0.3800         0.0655             0.3330              0.3761           0.0179              -0.2865           -0.0263                0.4533              0.8821
          titulm1b__fp16    titulm1b           fp16    0.4176         0.1242             0.7231             -0.0197          -0.0025               0.0000            0.0000                0.8595              0.9694
           titulm1b__nf4    titulm1b            nf4    0.4188         0.1267             0.5062              0.0000           0.0000               0.0201            0.0025                0.8768              0.9721
titulm1b__nf4_qlora_gold    titulm1b nf4_qlora_gold    0.4016         0.0927             0.5251             -0.2684          -0.0340              -0.2536           -0.0315                0.6415              0.9322
  titulm1b__nf4_qlora_kd    titulm1b   nf4_qlora_kd    0.4192         0.1246             0.6379             -0.0166          -0.0021               0.0032            0.0004                0.8623              0.9731
  llama1b: teacher +0.1445 - untrained base +0.0476 = headroom +0.0969
  titulm1b: teacher +0.1445 - untrained base +0.1267 = headroom +0.0178  <-- under 0.03; a retention ratio here is not meaningful

## 6. SIGNIFICANCE — paired bootstrap, chance-corrected composite
   ROBUST = significant with the same sign both with and without BoolQ

  cost of 4-bit quantization
    llama1b__nf4  -  llama1b__fp16   
      5task           (5 tasks) diff=-0.0443  CI95[-0.0709,-0.0193]  p=0.0000  SIGNIFICANT
      4task_no_boolq  (4 tasks) diff=-0.0104  CI95[-0.0355,+0.0151]  p=0.4192  n.s.
  Track A gain over quantized base
    llama1b__nf4_qlora_gold  -  llama1b__nf4   
      5task           (5 tasks) diff=+0.0116  CI95[-0.0271,+0.0505]  p=0.5672  n.s.
      4task_no_boolq  (4 tasks) diff=-0.0005  CI95[-0.0262,+0.0257]  p=0.9812  n.s.
  Track B gain over quantized base
    llama1b__nf4_qlora_kd  -  llama1b__nf4   
      5task           (5 tasks) diff=+0.0179  CI95[-0.0207,+0.0564]  p=0.3644  n.s.
      4task_no_boolq  (4 tasks) diff=+0.0134  CI95[-0.0123,+0.0390]  p=0.2932  n.s.
  TRACK B vs TRACK A (matched budget)
    llama1b__nf4_qlora_kd  -  llama1b__nf4_qlora_gold   
      5task           (5 tasks) diff=+0.0063  CI95[-0.0155,+0.0284]  p=0.5568  n.s.
      4task_no_boolq  (4 tasks) diff=+0.0139  CI95[-0.0083,+0.0352]  p=0.2156  n.s.
  cost of 4-bit quantization
    titulm1b__nf4  -  titulm1b__fp16   
      5task           (5 tasks) diff=+0.0025  CI95[-0.0156,+0.0211]  p=0.7908  n.s.
      4task_no_boolq  (4 tasks) diff=-0.0148  CI95[-0.0331,+0.0028]  p=0.1104  n.s.
  Track A gain over quantized base
    titulm1b__nf4_qlora_gold  -  titulm1b__nf4   
      5task           (5 tasks) diff=-0.0340  CI95[-0.0544,-0.0136]  p=0.0008  SIGNIFICANT
      4task_no_boolq  (4 tasks) diff=+0.0035  CI95[-0.0127,+0.0211]  p=0.6912  n.s.
  Track B gain over quantized base
    titulm1b__nf4_qlora_kd  -  titulm1b__nf4   
      5task           (5 tasks) diff=-0.0022  CI95[-0.0207,+0.0169]  p=0.8340  n.s.
      4task_no_boolq  (4 tasks) diff=+0.0123  CI95[-0.0048,+0.0298]  p=0.1496  n.s.
  TRACK B vs TRACK A (matched budget)
    titulm1b__nf4_qlora_kd  -  titulm1b__nf4_qlora_gold   
      5task           (5 tasks) diff=+0.0318  CI95[+0.0142,+0.0504]  p=0.0004  SIGNIFICANT
      4task_no_boolq  (4 tasks) diff=+0.0088  CI95[-0.0099,+0.0274]  p=0.3720  n.s.
  Bangla-pretrained vs general base (fp16)
    titulm1b__fp16  -  llama1b__fp16   
      5task           (5 tasks) diff=+0.0323  CI95[-0.0049,+0.0695]  p=0.0944  n.s.
      4task_no_boolq  (4 tasks) diff=+0.0464  CI95[+0.0145,+0.0787]  p=0.0032  SIGNIFICANT
  Bangla-pretrained vs general base (nf4)
    titulm1b__nf4  -  llama1b__nf4   [ROBUST]
      5task           (5 tasks) diff=+0.0792  CI95[+0.0388,+0.1193]  p=0.0004  SIGNIFICANT
      4task_no_boolq  (4 tasks) diff=+0.0419  CI95[+0.0075,+0.0750]  p=0.0168  SIGNIFICANT
  Bangla-pretrained vs general base (nf4_qlora_gold)
    titulm1b__nf4_qlora_gold  -  llama1b__nf4_qlora_gold   [ROBUST]
      5task           (5 tasks) diff=+0.0336  CI95[+0.0038,+0.0631]  p=0.0268  SIGNIFICANT
      4task_no_boolq  (4 tasks) diff=+0.0460  CI95[+0.0134,+0.0787]  p=0.0080  SIGNIFICANT
  Bangla-pretrained vs general base (nf4_qlora_kd)
    titulm1b__nf4_qlora_kd  -  llama1b__nf4_qlora_kd   [ROBUST]
      5task           (5 tasks) diff=+0.0591  CI95[+0.0296,+0.0880]  p=0.0000  SIGNIFICANT
      4task_no_boolq  (4 tasks) diff=+0.0408  CI95[+0.0089,+0.0722]  p=0.0112  SIGNIFICANT

## 7. XL-SUM LENGTH CHECK

                     arm  xlsum_rougeL  xlsum_rouge1  xlsum_bertscore  xlsum_pred_words  xlsum_ref_words  xlsum_empty
          titulm3b__fp16           NaN           NaN              NaN               NaN              NaN          NaN
           titulm1b__nf4        0.0493        0.0616              NaN              58.6             22.2          0.0
  titulm1b__nf4_qlora_kd        0.0602        0.0762              NaN              50.0             22.2          0.0
          titulm1b__fp16        0.0735        0.0978              NaN              58.7             22.2          0.0
titulm1b__nf4_qlora_gold        0.0439        0.0598              NaN              13.6             22.2         24.0
           llama1b__fp16        0.0646        0.0740              NaN              13.0             22.2          0.0
   llama1b__nf4_qlora_kd        0.0480        0.0557              NaN              13.4             22.2          0.0
 llama1b__nf4_qlora_gold        0.0393        0.0424              NaN              10.5             22.2          0.0
            llama1b__nf4        0.0531        0.0710              NaN              13.5             22.2          0.0

## 8. LIMITATIONS

  KD supervision was capped at 96 new tokens. 96.2% of teacher
  targets hit that ceiling and 88.2% end mid-sentence (mean 95.9 tokens,
  median 96). Track B therefore trained on truncated targets; this bounds
  what distillation could transfer and any KD result should be read as a lower bound.
  Single seed per condition (n=1): no variance estimate on training runs.
  The BoolQ scoring rule was selected on a 200-item dev slice from ONE arm
  (titulm1b__nf4) and applied uniformly; that arm carries a small optimism bias.
  BanglaMATH is restricted to numeric-gold rows; non-numeric answers are unscoreable
  by exact match and were excluded.

====================================================================================================
written to /content/tab_local/results/report/
  MASTER_TABLE.csv  PROPOSAL_METRICS.csv  significance_fixed.json  REPORT.md
====================================================================================================
```

&nbsp;