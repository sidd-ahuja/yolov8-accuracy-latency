# How much accuracy does a smaller detector cost?

**A controlled accuracy–latency study of YOLOv8 nano / small / medium**

**Paper:** [How_Much_Accuracy_Does_a_Smaller_Detector_Cost.pdf](How_Much_Accuracy_Does_a_Smaller_Detector_Cost.pdf)

Robots must detect objects within a fixed per-frame time budget on limited hardware, so engineers routinely trade
detector size for speed. This study measures that trade-off with model size as the **only** varied factor: three
pretrained YOLOv8 checkpoints on the same 500 COCO val2017 images (person, bicycle, car, dog), identical inference
settings, GPU and CPU latency, and paired bootstrap confidence intervals.

## Key results

| Model | Params | AP50 [95% CI] | AP50 small / large | Recall @ conf 0.25 | GPU ms (T4) | CPU ms (1 thread) |
|---|---|---|---|---|---|---|
| YOLOv8n | 3.2 M | 63.9 [60.9, 67.0] | 40.5 / 85.8 | 55.7 | 9.00 | 92.1 |
| YOLOv8s | 11.2 M | 72.2 [69.6, 75.1] | 52.0 / 89.8 | 64.8 | 14.72 | 224.3 |
| YOLOv8m | 25.9 M | 75.9 [73.3, 78.7] | 58.3 / 93.0 | 70.8 | 34.42 | 551.5 |

- **Diminishing returns:** nano → small buys 7.9× more AP50 per GPU millisecond than small → medium.
- **Small objects pay the price:** nano → medium gains 17.8 AP50 points on small objects but only 7.2 on large ones.
- **Misses, not false alarms:** larger models mainly find more objects; precision stays roughly constant.
- **Practical rule:** for a 30 FPS robot on T4-class hardware, YOLOv8s is the best balance.

## Run it

1. Open `yolov8_accuracy_latency.ipynb` in Google Colab.
2. *Runtime → Change runtime type → T4 GPU*.
3. *Runtime → Run all*. The notebook installs `ultralytics==8.4.193` and `pycocotools`, downloads the COCO
   annotations, the 500-image subset and the checkpoints, and runs everything end to end.
4. All numbers are written to `results/results.json` and downloaded as `paper17_results.zip`.

All randomness is seeded (subset selection, bootstrap), so accuracy results reproduce exactly.
**Latency varies between runs** on a shared cloud GPU: the outputs saved in this notebook come from a later run
(e.g. nano 8.58 ms GPU / 84.1 ms CPU) than the one reported in the paper (9.00 / 92.1 ms). The ordering, the
ratios and the conclusions are the same.

## Method in brief

- **Data:** COCO val2017, 4 classes, 500 images, class-balanced seeding (seed 0); 2,800 objects, 50% small.
- **Inference:** 640 px, batch 1, FP32, NMS IoU 0.7, max 100 detections, identical for all models.
- **Accuracy:** official `pycocotools` AP50 (conf 0.001), size- and class-stratified; deployment metrics at conf 0.25.
- **Latency:** pre-process + inference + post-process; 20 warm-up images, 5 timed passes with rotated model order.
- **Statistics:** paired image-level bootstrap (1,000 resamples), re-implemented AP verified against `pycocotools` to 1e-6.
- **Validation:** nano on the full val2017 gives 36.5 AP50:95 vs. the published 37.3.

## Context

Course paper for *Image Processing and Computer Vision* (M.Eng. Intelligent Robotics, Technische Hochschule
Deggendorf, WS 2026/27). Author: Siddharth Ahuja · [sidd-ahuja.github.io](https://sidd-ahuja.github.io)
