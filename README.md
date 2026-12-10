# Benchmarking Object Detectors for Batsman Localization in Cricket Broadcast Images

Project page for the paper

> S. Kumar, K. Laalenthika, S. Suares, and A. K. Pai, "Benchmarking Object Detectors for Batsman Localization in Cricket Broadcast Images," *under review*.

**Status.** The paper is under review. The full annotations, the training and evaluation code, the test-set predictions and the trained weights will be released in this repository upon publication. The images are available now on request (see [Getting the images](#getting-the-images)).

## About the study

Many cricket video analytics tasks, such as shot classification and batsman pose estimation, first need to locate the striker batsman. We built a manually annotated dataset of striker batsman boxes in broadcast cricket video and benchmarked fifteen detector configurations on it: YOLOv5, YOLOv8, YOLO11, YOLOv12 and YOLO26 (nano and small), RT-DETRv2 with ResNet-18 and ResNet-34 backbones (each trained with its native recipe and with the YOLO recipe), and RF-DETR-Nano. Each configuration was trained with three random seeds, and all 45 runs were evaluated with the same code. The detectors were also evaluated on two independent cricket datasets.

<p align="center"><img src="figures/sample_grid.jpg" width="95%"></p>
<p align="center"><em>Test frames with the annotated striker (green): one delivery view per shot type and three background frames without a striker.</em></p>

## Dataset

| Split | Frames | Video groups | Striker boxes | Background frames |
|---|---:|---:|---:|---:|
| Train | 13,369 | 290 | 8,177 | 5,193 |
| Validation | 3,846 | 78 | 2,378 | 1,469 |
| Test | 1,821 | 49 | 1,182 | 639 |
| **Total** | **19,036** | **417** | **11,737** | **7,301** |

- **Source.** The frames come from 447 broadcast videos of the CricShot10 dataset (Sen et al., 2021), covering ten shot types.
- **Scope.** The frames cover the standard broadcast view from behind the bowler, from the bowler's run-up to the end of the shot.
- **Annotation.** Each frame has at most one box, of class `batsman`, drawn in Roboflow around the whole striker, including the bat, gloves, pads, helmet or cap, and shoes. Three annotators drew the boxes and a fourth person reviewed them. Images are 640 × 640 pixels.
- **When the label stops.** The striker is labelled until the shot is completed. A batsman who starts running between the wickets is no longer the striker, and the frames after this point are kept as background frames.
- **Video-wise split.** Frames are split by source video, so near-identical frames of one delivery never appear in two splits. Videos that show the same delivery are kept together as one group. [`dataset/video_split.csv`](dataset/video_split.csv) lists every source video with its shot type, group, split, number of frames and number of frames with a striker.

<p align="center"><img src="figures/roboflow_annotation.jpg" width="45%"></p>

Twelve full-resolution sample frames with their annotations drawn are in [`samples/`](samples).

### Getting the images

The images are shared on request for non-commercial research, because the frames come from CricShot10 and broadcast footage.

1. Open the **[dataset folder on Google Drive](https://drive.google.com/drive/folders/1NSyhUUEAL2HMhTSTOEsywv4zvQ9Dx99w)** and click *Request access*.
2. In the message, give your name, affiliation and intended use, and confirm that you will use the data for non-commercial research only.
3. After approval, download `video_wise_split.zip` (730 MB). It contains the images, labels in YOLO format, COCO annotation files and the split file.

## Evaluation protocol

All configurations are evaluated on the test split with the same COCO scoring code. The paper reports mAP@0.50:0.95, mAP@0.50 and mAP@0.75, and three localization measures at the confidence threshold tuned on the validation split: the share of strikers found (IoU of at least 0.5), found with a good fit (IoU of at least 0.75), and found with all four box edges within 5% of the box height. It also reports missed strikers and false detections, inference speed, and results on two independent datasets (Ahmad et al. and the PlayerTypeDetection dataset of Dihan et al.).

## Citation

If you use the dataset, please cite our paper and the CricShot10 dataset from which the frames are taken:

```bibtex
@article{kumar2026batsman,
  title   = {Benchmarking Object Detectors for Batsman Localization in Cricket Broadcast Images},
  author  = {Kumar, Sarvesh and Laalenthika, Konthalapalli and Suares, Sweedle and Pai, Abhilash K},
  journal = {Under review},
  year    = {2026}
}

@article{sen2021cricshotclassify,
  title   = {CricShotClassify: An Approach to Classifying Batting Shots from Cricket Videos Using a Convolutional Neural Network and Gated Recurrent Unit},
  author  = {Sen, Anik and Deb, Kaushik and Dhar, Pranab Kumar and Koshiba, Takeshi},
  journal = {Sensors},
  volume  = {21},
  number  = {8},
  pages   = {2846},
  year    = {2021},
  doi     = {10.3390/s21082846}
}
```

## Licence

The sample images, the split list and the annotations are released under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) for non-commercial research. The frames remain subject to the terms of CricShot10 and to the rights of the original broadcasters. See [`LICENSE`](LICENSE).

## Acknowledgements

We thank Manipal Academy of Higher Education (MAHE), Manipal, for the computing infrastructure.
