# Ready-trained hand detectors (YOLO26n)

Used by Part 7 of the lab when a student has no GPU or training fails (`HAND_WEIGHTS_URL`).

| File | Training data | Validation AP@0.5 (webcam-style / everyday / close-up) |
|---|---|---|
| `hand_yolo26n_5ep.pt` | `hands_lab` (1,900 images: HaGRID, COCO-WholeBody, hand close-ups), 5 epochs at 640 px, the same recipe as the lab | 0.98 / 0.69 / 0.93 |
| `hand_yolo26n_20ep_no_closeups.pt` | 2,200 HaGRID and COCO-WholeBody images (no close-ups), 20 epochs at 640 px | 0.99 / 0.78 / 0.48 |

Use on a laptop webcam:

```
pip install ultralytics
yolo predict model=hand_yolo26n_5ep.pt source=0 show=True
```

The training data includes HaGRID (CC BY-SA 4.0 variant), COCO-WholeBody annotations (CC BY-NC 4.0) and the Ultralytics hand-keypoints dataset (CC BY-NC-SA 4.0), so these weights are for non-commercial teaching use.
