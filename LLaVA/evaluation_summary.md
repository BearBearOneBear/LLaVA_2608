# Stage-2 Checkpoint Evaluation Summary

> This report is intentionally self-contained. Failed evaluators are shown as FAILED and their unavailable metrics appear as N/A.

## 0. Execution status

| step | status | exit code |
|---|---|---:|
| integrity | SUCCESS | 0 |
| weight_audit | SUCCESS | 0 |
| behavior_base_normal | SUCCESS | 0 |
| behavior_stage1_normal | SUCCESS | 0 |
| behavior_stage2_normal | SUCCESS | 0 |
| behavior_stage2_shuffled | SUCCESS | 0 |
| behavior_stage2_blank | SUCCESS | 0 |
| behavior_stage2_none | SUCCESS | 0 |
| representation | SUCCESS | 0 |
| language_base | SUCCESS | 0 |
| language_stage2 | SUCCESS | 0 |
| stage3_normal | SUCCESS | 0 |
| stage3_shuffled | SUCCESS | 0 |
| stage3_blank | SUCCESS | 0 |
| stage3_none | SUCCESS | 0 |

## 1. Training and checkpoint state

- Stage1 projector path: `/home/seunghoon/codes/intern/LLaVA_2607/LLaVA/checkpoints/geometry_stage1/mm_projector.bin`
- Stage1 projector exists: yes
- Stage2 full-model weight files found: 3
- `trainer_state.json` available: yes
- Best checkpoint: `./checkpoints/geometry_stage2/checkpoint-506`
- Best metric: 0.1581
- Final global step: 506
- Final epoch: 1.9990
- Recorded train-loss points: 51
- First / final train loss: 2.6081 / 0.1276
- Min / max train loss: 0.1069 / 2.6081
- Best recorded eval loss: 0.1581

### Eval-loss history

| step | epoch | eval loss |
|---:|---:|---:|
| 253 | 1.0000 | 0.1885 |
| 506 | 2.0000 | 0.1581 |

### Recent train-loss history (last up to 20 points)

| step | epoch | loss | learning rate |
|---:|---:|---:|---:|
| 310 | 1.2200 | 0.1390 | 0.0000 |
| 320 | 1.2600 | 0.1530 | 0.0000 |
| 330 | 1.3000 | 0.1426 | 0.0000 |
| 340 | 1.3400 | 0.1238 | 0.0000 |
| 350 | 1.3800 | 0.1336 | 0.0000 |
| 360 | 1.4200 | 0.1249 | 0.0000 |
| 370 | 1.4600 | 0.1431 | 0.0000 |
| 380 | 1.5000 | 0.1282 | 0.0000 |
| 390 | 1.5400 | 0.1190 | 0.0000 |
| 400 | 1.5800 | 0.1250 | 0.0000 |
| 410 | 1.6200 | 0.1107 | 0.0000 |
| 420 | 1.6600 | 0.1069 | 0.0000 |
| 430 | 1.7000 | 0.1269 | 0.0000 |
| 440 | 1.7400 | 0.1235 | 0.0000 |
| 450 | 1.7800 | 0.1185 | 0.0000 |
| 460 | 1.8200 | 0.1106 | 0.0000 |
| 470 | 1.8600 | 0.1096 | 0.0000 |
| 480 | 1.9000 | 0.1109 | 0.0000 |
| 490 | 1.9400 | 0.1203 | 0.0000 |
| 500 | 1.9800 | 0.1276 | 0.0000 |

## 2. Weight changes

LLM rows compare original LLaVA-1.5 to Stage2. Projector rows compare Stage1 projector to Stage2 projector.

- Base checkpoint: `/home/seunghoon/.cache/huggingface/hub/models--liuhaotian--llava-v1.5-7b/snapshots/4481d270cc22fd5c4d1bb5df129622006ccd9234`
- Stage2 checkpoint: `/home/seunghoon/codes/intern/LLaVA_2607/LLaVA/checkpoints/geometry_stage2`
- LLM tensors compared: 291
- LLM layers found: 32
- Projector tensors compared: 4
- Sampled |Δw| p50 / p90 / p95 / p99: 0.0001 / 0.0003 / 0.0004 / 0.0005

### LLM layer-wise delta

| layer | relative Δ norm | weight cosine | Δ norm | Δ mean | Δ std |
|---:|---:|---:|---:|---:|---:|
| 0 | 0.0120 | 0.9999 | 2.5895 | 0.0000 | 0.0002 |
| 1 | 0.0103 | 0.9999 | 2.7034 | 0.0000 | 0.0002 |
| 2 | 0.0100 | 1.0000 | 2.7496 | 0.0000 | 0.0002 |
| 3 | 0.0104 | 0.9999 | 2.8114 | 0.0000 | 0.0002 |
| 4 | 0.0104 | 0.9999 | 2.8631 | 0.0000 | 0.0002 |
| 5 | 0.0104 | 0.9999 | 2.8945 | -0.0000 | 0.0002 |
| 6 | 0.0110 | 0.9999 | 2.9790 | 0.0000 | 0.0002 |
| 7 | 0.0110 | 0.9999 | 2.9680 | -0.0000 | 0.0002 |
| 8 | 0.0111 | 0.9999 | 3.0201 | -0.0000 | 0.0002 |
| 9 | 0.0110 | 0.9999 | 3.0105 | 0.0000 | 0.0002 |
| 10 | 0.0112 | 0.9999 | 3.0860 | -0.0000 | 0.0002 |
| 11 | 0.0113 | 0.9999 | 3.0606 | -0.0000 | 0.0002 |
| 12 | 0.0112 | 0.9999 | 3.0671 | -0.0000 | 0.0002 |
| 13 | 0.0112 | 0.9999 | 3.0906 | -0.0000 | 0.0002 |
| 14 | 0.0114 | 0.9999 | 3.1244 | -0.0000 | 0.0002 |
| 15 | 0.0114 | 0.9999 | 3.1346 | 0.0000 | 0.0002 |
| 16 | 0.0110 | 0.9999 | 3.0534 | -0.0000 | 0.0002 |
| 17 | 0.0109 | 0.9999 | 3.0279 | 0.0000 | 0.0002 |
| 18 | 0.0109 | 0.9999 | 3.0245 | 0.0000 | 0.0002 |
| 19 | 0.0109 | 0.9999 | 3.0228 | -0.0000 | 0.0002 |
| 20 | 0.0106 | 0.9999 | 2.9569 | 0.0000 | 0.0002 |
| 21 | 0.0106 | 0.9999 | 2.9414 | 0.0000 | 0.0002 |
| 22 | 0.0105 | 0.9999 | 2.9490 | -0.0000 | 0.0002 |
| 23 | 0.0103 | 0.9999 | 2.9151 | -0.0000 | 0.0002 |
| 24 | 0.0105 | 0.9999 | 2.9395 | -0.0000 | 0.0002 |
| 25 | 0.0102 | 0.9999 | 2.8931 | -0.0000 | 0.0002 |
| 26 | 0.0103 | 0.9999 | 2.9418 | -0.0000 | 0.0002 |
| 27 | 0.0098 | 1.0000 | 2.8281 | 0.0000 | 0.0002 |
| 28 | 0.0098 | 1.0000 | 2.8203 | -0.0000 | 0.0002 |
| 29 | 0.0099 | 1.0000 | 2.8445 | 0.0000 | 0.0002 |
| 30 | 0.0095 | 1.0000 | 2.7731 | 0.0000 | 0.0002 |
| 31 | 0.0094 | 1.0000 | 2.7558 | -0.0000 | 0.0002 |
| other | 0.0187 | 0.9998 | 5.6233 | -0.0000 | 0.0003 |

### LLM module-wise delta

| module | relative Δ norm | weight cosine | Δ norm |
|---|---:|---:|---:|
| embed_tokens | 0.0017 | 1.0000 | 0.3246 |
| final_norm | 0.0000 | 1.0000 | 0.0000 |
| input_layernorm | 0.0001 | 1.0000 | 0.0201 |
| lm_head | 0.0284 | 0.9996 | 5.6140 |
| mlp.down_proj | 0.0111 | 0.9999 | 7.6755 |
| mlp.gate_proj | 0.0109 | 0.9999 | 8.1186 |
| mlp.up_proj | 0.0113 | 0.9999 | 7.8655 |
| post_attention_layernorm | 0.0003 | 1.0000 | 0.0350 |
| self_attn.k_proj | 0.0090 | 1.0000 | 5.0195 |
| self_attn.o_proj | 0.0116 | 0.9999 | 4.4030 |
| self_attn.q_proj | 0.0092 | 1.0000 | 5.0375 |
| self_attn.v_proj | 0.0114 | 0.9999 | 4.3664 |

### Projector Stage1 → Stage2

| Stage1 tensor | relative Δ norm | weight cosine | Δ norm |
|---|---:|---:|---:|
| model.mm_projector.0.bias | 0.0182 | 0.9998 | 0.0226 |
| model.mm_projector.0.weight | 0.0150 | 0.9999 | 0.6750 |
| model.mm_projector.2.bias | 0.0150 | 0.9999 | 0.0104 |
| model.mm_projector.2.weight | 0.0211 | 0.9998 | 1.0917 |

## 3. Behavior — normal images

| metric | base | stage1 | stage2 |
|---|---:|---:|---:|
| Stage1 concept accuracy | 0.3700 | 0.9617 | 0.4433 |
| Stage2 local concept accuracy | 0.0504 | 0.0022 | 0.9137 |
| Stage2 anchor fact micro-F1 | 0.0000 | 0.0000 | 0.7861 |
| Stage2 anchor parse success | 0.0000 | 0.0007 | 1.0000 |
| Stage2 pair inconsistency | N/A | N/A | 0.0181 |

### Stage2 image ablation

`none` removes the image token/tensor; `blank` keeps the visual pathway with a white image; `shuffled` supplies a mismatched image.

| image mode | local concept acc | anchor fact F1 | anchor parse | normal - mode F1 |
|---|---:|---:|---:|---:|
| normal | 0.9137 | 0.7861 | 1.0000 | N/A |
| shuffled | 0.0033 | 0.0728 | 1.0000 | 0.7133 |
| blank | 0.0370 | 0.0454 | 1.0000 | 0.7407 |
| none | 0.0404 | 0.0633 | 1.0000 | 0.7228 |

- Visual gain (normal - none), local concept accuracy: 0.8733
- Visual gain (normal - none), anchor fact F1: 0.7228

## 4. Representation anchor sanity check

- Stage2-test samples in Experiment A: 2700
- Stage3-base samples in Experiment B: 200
- Layers: [8, 16, 24, 32]
- Best Stage2 layer by centered visual separation: 24 (separation 0.8644)

### A. Stage2 visual anchor

Δvisual = h_normal - h_blank. Centered values additionally subtract the dataset mean residual.

| model | layer | raw S_same | raw S_diff | raw sep | raw random | centered S_same | centered S_diff | centered sep | centered random | shuffled centered sep | mean ||Δvisual|| | h_normal random |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| llava-v1.5-7b | 8 | 0.8537 | 0.8150 | 0.0387 | 0.8165 | 0.2614 | -0.0022 | 0.2636 | 0.0075 | 0.2632 | 1.2076 | 0.9825 |
| llava-v1.5-7b | 16 | 0.8150 | 0.7745 | 0.0406 | 0.7760 | 0.2813 | 0.0223 | 0.2590 | 0.0318 | 0.2592 | 10.7186 | 0.9240 |
| llava-v1.5-7b | 24 | 0.7728 | 0.6871 | 0.0857 | 0.6903 | 0.2952 | -0.0063 | 0.3015 | 0.0047 | 0.3015 | 38.6587 | 0.9016 |
| llava-v1.5-7b | 32 | 0.6727 | 0.5970 | 0.0757 | 0.5998 | 0.1980 | -0.0046 | 0.2026 | 0.0028 | 0.2028 | 55.3863 | 0.8317 |
| stage2 | 8 | 0.9319 | 0.8111 | 0.1209 | 0.8155 | 0.6232 | -0.0210 | 0.6441 | 0.0027 | 0.6427 | 1.9918 | 0.9918 |
| stage2 | 16 | 0.8834 | 0.6911 | 0.1923 | 0.6982 | 0.6338 | -0.0213 | 0.6552 | 0.0027 | 0.6541 | 3.9557 | 0.9918 |
| stage2 | 24 | 0.9005 | 0.3633 | 0.5372 | 0.3830 | 0.8488 | -0.0157 | 0.8644 | 0.0160 | 0.8634 | 14.9788 | 0.9578 |
| stage2 | 32 | 0.8878 | 0.3476 | 0.5402 | 0.3674 | 0.8308 | -0.0179 | 0.8487 | 0.0132 | 0.8475 | 28.6758 | 0.9584 |

### Concept-wise S_same at selected layer 24

| model | concept | raw S_same | centered S_same |
|---|---|---:|---:|
| llava-v1.5-7b | alternate_interior_angles | 0.7854 | 0.3111 |
| llava-v1.5-7b | central_angle | 0.7720 | 0.4243 |
| llava-v1.5-7b | circle_chord | 0.7582 | 0.5163 |
| llava-v1.5-7b | circle_diameter | 0.7763 | 0.4885 |
| llava-v1.5-7b | circle_radius | 0.7515 | 0.5463 |
| llava-v1.5-7b | circle_sector | 0.7423 | 0.3754 |
| llava-v1.5-7b | circle_tangent | 0.7887 | 0.3395 |
| llava-v1.5-7b | corresponding_angles | 0.8094 | 0.3480 |
| llava-v1.5-7b | cyclic_quadrilateral | 0.7616 | 0.2504 |
| llava-v1.5-7b | equilateral_triangle | 0.7952 | 0.2235 |
| llava-v1.5-7b | inscribed_angle | 0.7596 | 0.3917 |
| llava-v1.5-7b | isosceles_triangle | 0.7727 | 0.1994 |
| llava-v1.5-7b | parallelogram | 0.7761 | 0.2823 |
| llava-v1.5-7b | rectangle | 0.7372 | 0.2392 |
| llava-v1.5-7b | rhombus | 0.7011 | 0.2581 |
| llava-v1.5-7b | right_triangle | 0.7599 | 0.1743 |
| llava-v1.5-7b | same_side_interior_angles | 0.8152 | 0.3621 |
| llava-v1.5-7b | square | 0.7362 | 0.3436 |
| llava-v1.5-7b | trapezoid | 0.7678 | 0.2276 |
| llava-v1.5-7b | triangle_altitude | 0.7689 | 0.1982 |
| llava-v1.5-7b | triangle_angle_bisector | 0.7739 | 0.1901 |
| llava-v1.5-7b | triangle_centroid | 0.7874 | 0.2237 |
| llava-v1.5-7b | triangle_circumcenter | 0.8058 | 0.3167 |
| llava-v1.5-7b | triangle_incenter | 0.7849 | 0.1236 |
| llava-v1.5-7b | triangle_median | 0.7717 | 0.1618 |
| llava-v1.5-7b | triangle_perpendicular_bisector | 0.7999 | 0.2063 |
| llava-v1.5-7b | vertical_angles | 0.8071 | 0.2485 |
| stage2 | alternate_interior_angles | 0.9195 | 0.8617 |
| stage2 | central_angle | 0.9500 | 0.9213 |
| stage2 | circle_chord | 0.9059 | 0.8530 |
| stage2 | circle_diameter | 0.9473 | 0.9127 |
| stage2 | circle_radius | 0.9334 | 0.9079 |
| stage2 | circle_sector | 0.9461 | 0.9186 |
| stage2 | circle_tangent | 0.9346 | 0.8858 |
| stage2 | corresponding_angles | 0.9282 | 0.8735 |
| stage2 | cyclic_quadrilateral | 0.9386 | 0.8937 |
| stage2 | equilateral_triangle | 0.8999 | 0.8594 |
| stage2 | inscribed_angle | 0.9235 | 0.8555 |
| stage2 | isosceles_triangle | 0.8763 | 0.8316 |
| stage2 | parallelogram | 0.8674 | 0.8053 |
| stage2 | rectangle | 0.7765 | 0.7879 |
| stage2 | rhombus | 0.8736 | 0.8465 |
| stage2 | right_triangle | 0.8516 | 0.8056 |
| stage2 | same_side_interior_angles | 0.9252 | 0.8713 |
| stage2 | square | 0.8778 | 0.8626 |
| stage2 | trapezoid | 0.7897 | 0.7070 |
| stage2 | triangle_altitude | 0.8837 | 0.8290 |
| stage2 | triangle_angle_bisector | 0.9011 | 0.8446 |
| stage2 | triangle_centroid | 0.9167 | 0.8522 |
| stage2 | triangle_circumcenter | 0.9545 | 0.9214 |
| stage2 | triangle_incenter | 0.9015 | 0.7578 |
| stage2 | triangle_median | 0.8893 | 0.8184 |
| stage2 | triangle_perpendicular_bisector | 0.8914 | 0.8064 |
| stage2 | vertical_angles | 0.9103 | 0.8262 |

### B. Student compatibility

Matched compares the same geometry; mismatched deterministically shuffles the teacher side while keeping the student fixed. Margin = matched - mismatched.

| student | layer | teacher | state | matched cosine | mismatched cosine | margin |
|---|---:|---|---|---:|---:|---:|
| vicuna-7b-v1.5 | 8 | T1 | h_pre | 0.7064 | 0.7054 | 0.0010 |
| vicuna-7b-v1.5 | 8 | T1 | delta | 0.1273 | 0.1243 | 0.0030 |
| vicuna-7b-v1.5 | 8 | T2 | h_pre | 0.7210 | 0.7188 | 0.0021 |
| vicuna-7b-v1.5 | 8 | T2 | delta | 0.0517 | 0.0619 | -0.0102 |
| vicuna-7b-v1.5 | 16 | T1 | h_pre | 0.3150 | 0.3150 | -0.0000 |
| vicuna-7b-v1.5 | 16 | T1 | delta | 0.0772 | 0.0748 | 0.0024 |
| vicuna-7b-v1.5 | 16 | T2 | h_pre | 0.3113 | 0.3109 | 0.0004 |
| vicuna-7b-v1.5 | 16 | T2 | delta | 0.0374 | 0.0417 | -0.0042 |
| vicuna-7b-v1.5 | 24 | T1 | h_pre | 0.3380 | 0.3362 | 0.0018 |
| vicuna-7b-v1.5 | 24 | T1 | delta | 0.0787 | 0.0690 | 0.0097 |
| vicuna-7b-v1.5 | 24 | T2 | h_pre | 0.3373 | 0.3350 | 0.0023 |
| vicuna-7b-v1.5 | 24 | T2 | delta | 0.0135 | 0.0119 | 0.0016 |
| vicuna-7b-v1.5 | 32 | T1 | h_pre | 0.1817 | 0.1806 | 0.0011 |
| vicuna-7b-v1.5 | 32 | T1 | delta | 0.0075 | 0.0043 | 0.0032 |
| vicuna-7b-v1.5 | 32 | T2 | h_pre | 0.1839 | 0.1825 | 0.0014 |
| vicuna-7b-v1.5 | 32 | T2 | delta | -0.0250 | -0.0212 | -0.0038 |
| stage2-text | 8 | T1 | h_pre | 0.9034 | 0.9019 | 0.0014 |
| stage2-text | 8 | T1 | delta | 0.2303 | 0.2238 | 0.0065 |
| stage2-text | 8 | T2 | h_pre | 0.9167 | 0.9137 | 0.0030 |
| stage2-text | 8 | T2 | delta | 0.1122 | 0.1286 | -0.0165 |
| stage2-text | 16 | T1 | h_pre | 0.9169 | 0.9153 | 0.0016 |
| stage2-text | 16 | T1 | delta | 0.2887 | 0.2706 | 0.0180 |
| stage2-text | 16 | T2 | h_pre | 0.9344 | 0.9310 | 0.0034 |
| stage2-text | 16 | T2 | delta | 0.1146 | 0.1445 | -0.0299 |
| stage2-text | 24 | T1 | h_pre | 0.9301 | 0.9284 | 0.0018 |
| stage2-text | 24 | T1 | delta | 0.1553 | 0.1292 | 0.0260 |
| stage2-text | 24 | T2 | h_pre | 0.9478 | 0.9447 | 0.0030 |
| stage2-text | 24 | T2 | delta | 0.0194 | 0.0384 | -0.0191 |
| stage2-text | 32 | T1 | h_pre | 0.9284 | 0.9265 | 0.0019 |
| stage2-text | 32 | T1 | delta | 0.1673 | 0.1387 | 0.0286 |
| stage2-text | 32 | T2 | h_pre | 0.9463 | 0.9431 | 0.0032 |
| stage2-text | 32 | T2 | delta | 0.0371 | 0.0545 | -0.0174 |

### Teacher T1 vs T2 visual-residual size

| layer | mean ||Δvisual T1|| | mean ||Δvisual T2|| | T2/T1 norm | cosine(T1,T2) |
|---:|---:|---:|---:|---:|
| 8 | 1.8308 | 1.5216 | 0.8311 | 0.9278 |
| 16 | 3.9784 | 2.9341 | 0.7375 | 0.8246 |
| 24 | 13.8633 | 10.0739 | 0.7267 | 0.8914 |
| 32 | 26.3666 | 18.9553 | 0.7189 | 0.8828 |

### Student Δtext size

| student | layer | mean | std | p10 | p50 | p90 |
|---|---:|---:|---:|---:|---:|---:|
| vicuna-7b-v1.5 | 8 | 3.2238 | 0.3394 | 2.7336 | 3.2668 | 3.6681 |
| vicuna-7b-v1.5 | 16 | 19.4807 | 1.7636 | 17.3758 | 19.5513 | 21.2588 |
| vicuna-7b-v1.5 | 24 | 47.7839 | 5.9503 | 40.3478 | 47.2622 | 51.7854 |
| vicuna-7b-v1.5 | 32 | 76.0212 | 8.6632 | 62.6222 | 77.0411 | 83.9220 |
| stage2-text | 8 | 2.2701 | 0.3252 | 1.8225 | 2.3002 | 2.6929 |
| stage2-text | 16 | 6.3762 | 0.8437 | 5.2392 | 6.6010 | 7.3335 |
| stage2-text | 24 | 12.7037 | 1.2426 | 11.1973 | 12.8329 | 14.0377 |
| stage2-text | 32 | 27.7736 | 2.7176 | 24.5657 | 27.9830 | 30.8139 |

## 5. Language preservation

- Base WikiText-2 PPL: N/A
- Stage2 WikiText-2 PPL: N/A
- ΔPPL (Stage2 - Base): N/A
- Base DSL leak rate: 0.0000
- Stage2 DSL leak rate: 0.0000

## 6. Stage3 transfer — normal images

| condition | parse | fact F1 | point F1 | Δ fact F1 vs base | visual gain vs none |
|---|---:|---:|---:|---:|---:|
| stage3_base | 1.0000 | 0.7269 | 0.9455 | 0.0000 | 0.3271 |
| stage3_values | 1.0000 | 0.6699 | 0.8909 | -0.0570 | 0.2750 |
| stage3_unseen | 1.0000 | 0.7161 | 0.9429 | -0.0108 | 0.3221 |
| stage3_wide | 1.0000 | 0.6817 | 0.9195 | -0.0452 | 0.3053 |

### Stage3 image-mode ablation — fact micro-F1

| condition | normal | shuffled | blank | none |
|---|---:|---:|---:|---:|
| stage3_base | 0.7269 | 0.2820 | 0.2882 | 0.3998 |
| stage3_values | 0.6699 | 0.2533 | 0.2871 | 0.3949 |
| stage3_unseen | 0.7161 | 0.2777 | 0.2825 | 0.3940 |
| stage3_wide | 0.6817 | 0.2671 | 0.2685 | 0.3764 |

### Stage3 stratified metrics — normal images

#### stage3_base

**Point count**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| 2-4 | 1166 | 1.0000 | 0.7997 | 0.9755 |
| 5-6 | 791 | 1.0000 | 0.6471 | 0.9135 |

**Ignored symbol / original-arrow presence**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| absent | 1565 | 1.0000 | 0.7308 | 0.9439 |
| present | 392 | 1.0000 | 0.7123 | 0.9514 |

**Actual unseen-symbol presence**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| absent | 1957 | 1.0000 | 0.7269 | 0.9455 |

**Collinearity**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| has_3plus_collinear | 1120 | 1.0000 | 0.6776 | 0.9297 |
| no_3plus_collinear | 837 | 1.0000 | 0.8079 | 0.9728 |

**Values in diagram**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| false | 1957 | 1.0000 | 0.7269 | 0.9455 |

#### stage3_values

**Point count**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| 2-4 | 965 | 1.0000 | 0.7067 | 0.8946 |
| 5-6 | 600 | 1.0000 | 0.6250 | 0.8865 |

**Ignored symbol / original-arrow presence**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| absent | 1565 | 1.0000 | 0.6699 | 0.8909 |

**Actual unseen-symbol presence**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| absent | 1565 | 1.0000 | 0.6699 | 0.8909 |

**Collinearity**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| has_3plus_collinear | 807 | 1.0000 | 0.6357 | 0.8847 |
| no_3plus_collinear | 758 | 1.0000 | 0.7141 | 0.8992 |

**Values in diagram**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| true | 1565 | 1.0000 | 0.6699 | 0.8909 |

#### stage3_unseen

**Point count**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| 2-4 | 1219 | 1.0000 | 0.7947 | 0.9759 |
| 5-6 | 926 | 1.0000 | 0.6396 | 0.9117 |

**Ignored symbol / original-arrow presence**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| absent | 1712 | 1.0000 | 0.7198 | 0.9417 |
| present | 433 | 1.0000 | 0.7022 | 0.9473 |

**Actual unseen-symbol presence**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| absent | 1957 | 1.0000 | 0.7269 | 0.9455 |
| present | 188 | 1.0000 | 0.6264 | 0.9205 |

**Collinearity**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| has_3plus_collinear | 1260 | 1.0000 | 0.6679 | 0.9265 |
| no_3plus_collinear | 885 | 1.0000 | 0.8011 | 0.9735 |

**Values in diagram**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| false | 2145 | 1.0000 | 0.7161 | 0.9429 |

**Unseen symbol type (non-exclusive)**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| double bar | 188 | 1.0000 | 0.6264 | 0.9205 |
| triple bar | 24 | 1.0000 | 0.5408 | 0.8993 |

#### stage3_wide

**Point count**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| 11-12+ | 52 | 1.0000 | 0.4684 | 0.7799 |
| 2-4 | 1166 | 1.0000 | 0.7997 | 0.9755 |
| 5-6 | 811 | 1.0000 | 0.6466 | 0.9138 |
| 7-8 | 245 | 1.0000 | 0.5531 | 0.8683 |
| 9-10 | 73 | 1.0000 | 0.4971 | 0.8179 |

**Ignored symbol / original-arrow presence**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| absent | 1886 | 1.0000 | 0.6829 | 0.9173 |
| present | 461 | 1.0000 | 0.6769 | 0.9283 |

**Actual unseen-symbol presence**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| absent | 2347 | 1.0000 | 0.6817 | 0.9195 |

**Collinearity**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| has_3plus_collinear | 1503 | 1.0000 | 0.6306 | 0.8998 |
| no_3plus_collinear | 844 | 1.0000 | 0.8039 | 0.9715 |

**Values in diagram**

| bucket | n | parse | fact F1 | point F1 |
|---|---:|---:|---:|---:|
| false | 2347 | 1.0000 | 0.6817 | 0.9195 |

## 7. What to download

This Markdown file is the primary human-readable artifact. It includes training/checkpoint state, weight changes, behavior, representation-anchor checks, language preservation, Stage3 transfer, and failed-step diagnostics.

For machine-readable full detail, `evaluation_summary.json` contains the same sections plus the complete representation JSON and detailed weight tables.
