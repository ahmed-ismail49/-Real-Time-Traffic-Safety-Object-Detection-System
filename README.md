# Real-Time Traffic Object Detection System
## YOLO11s — ROD Fine-Tuning Evaluation

This document summarizes the validation performance of the fine-tuned **YOLO11s** object detection model on the **ROD validation dataset**.

The model detects four traffic-object classes:

- Pedestrian
- Car
- Bus
- Truck

> **Evaluation summary:** Precision **88.88%** · Recall **85.41%** · mAP@50 **90.72%** · mAP@50–95 **66.66%**

## 1. Evaluation setup

| Parameter | Configuration |
|---|---|
| Model | YOLO11s |
| Framework | Ultralytics 8.4.227 |
| Python | 3.11.9 |
| PyTorch | 2.15.0+cpu |
| Dataset split | ROD validation set |
| Validation images | 1,093 |
| Ground-truth instances | 2,345 |
| Image size | 640 × 640 |
| Batch size | 8 |
| Device | CPU |
| Number of classes | 4 |

## 2. Overall metrics

| Metric | Result |
|---|---:|
| Precision | 88.88% |
| Recall | 85.41% |
| mAP@50 | 90.72% |
| mAP@50–95 | 66.66% |

### Metric definitions

- **Precision:** Fraction of predicted detections that are correct.
- **Recall:** Fraction of ground-truth objects successfully detected.
- **mAP@50:** Mean Average Precision at an Intersection over Union (IoU) threshold of 0.50.
- **mAP@50–95:** Mean Average Precision averaged over IoU thresholds from 0.50 through 0.95.

## 3. Per-class results

| Class | Precision | Recall | mAP@50 | mAP@50–95 |
|---|---:|---:|---:|---:|
| Pedestrian | 81.3% | 81.8% | 86.7% | 58.2% |
| Car | 90.9% | 85.4% | 92.2% | 65.7% |
| Bus | 87.8% | 86.4% | 91.6% | 72.3% |
| Truck | 95.5% | 88.1% | 92.3% | 70.5% |

### Observations

- **Pedestrian** has the lowest class mAP@50 (86.7%) and mAP@50–95 (58.2%), making it the clearest candidate for further improvement.
- **Car** achieves 92.2% mAP@50 with 90.9% precision.
- **Bus** achieves the highest mAP@50–95 (72.3%), indicating the strongest localization performance under stricter IoU thresholds among the four classes.
- **Truck** achieves the highest precision (95.5%) and mAP@50 (92.3%).

## 4. Inference performance

Evaluation was performed on an **AMD Ryzen 7 7700X CPU**.

| Processing stage | Average time per image |
|---|---:|
| Preprocessing | 0.5 ms |
| Inference | 58.6 ms |
| Postprocessing | 0.3 ms |

The reported model inference time is approximately **58.6 ms per image**, excluding preprocessing and postprocessing. This is equivalent to roughly **17.1 inference operations per second** (1,000 / 58.6).

This figure is not the throughput of the complete real-time application. End-to-end throughput may also depend on image capture, resizing, data transfer, rendering, and application-level processing.

## 5. Interpretation

The fine-tuned model demonstrates promising validation performance across all four target categories. The overall mAP@50 is 90.72%, while mAP@50–95 is 66.66%.

The gap between these two metrics suggests that precise bounding-box localization at stricter IoU thresholds remains an opportunity for improvement. Pedestrian detection is the weakest class by mAP, and may benefit from targeted data review, augmentation, or further training.

## 6. Limitations

- Results are from the validation split; they should not be presented as independent test-set performance.
- Evaluation was run on CPU, not GPU.
- Performance under different lighting, weather, camera angles, and traffic conditions requires additional real-world testing.
- A controlled before-and-after comparison against the original BDD model has not yet been completed on the same ROD validation split.

## 7. Recommended next steps

1. Evaluate the checkpoint on an independent test set.
2. Compare the fine-tuned model with the original BDD model using the same dataset split and evaluation settings.
3. Inspect pedestrian false positives and false negatives, then consider targeted data balancing or augmentation.
4. Measure end-to-end application throughput on the intended deployment hardware.
5. Test robustness across varied environmental and camera conditions.

## 8. Model and output locations

- **Model checkpoint:** `ROD_Filtering/besssttt/best.pt`
- **Evaluation output directory:** `runs/detect/runs/rod_after_finetune`

## 9. Evaluation environment

- Ultralytics: `8.4.227`
- Python: `3.11.9`
- PyTorch: `2.15.0+cpu`
- Device: CPU
- CPU: AMD Ryzen 7 7700X

---

*This README reports the metrics and environment supplied for this evaluation. It does not claim independent test performance or a measured end-to-end application frame rate.*
