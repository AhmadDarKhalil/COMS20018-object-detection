# Detection playground

Three small interactive demos for COMS20018 Lecture 20 (object detection):

1. **IoU**: drag and resize a ground-truth box and a prediction; see the overlap, the union and whether the prediction counts as correct.
2. **NMS**: step through greedy non-maximum suppression on the real raw boxes of YOLO11n (a cat, then a bus), and change the IoU threshold.
3. **Precision, recall and AP**: move the score threshold on real YOLO26n detections of people; boxes turn TP, FP or FN, and a dot moves along the precision-recall curve.

**To use it:** download this folder and open `index.html` in a web browser. No installation and no internet connection needed.

Detections: Ultralytics YOLO11n and YOLO26n. Photos: the Ultralytics sample image `bus.jpg`; COCO val2017 images (Lin et al., 2014) from Flickr under CC BY 2.0: links to the original photos are at the bottom of the page.
