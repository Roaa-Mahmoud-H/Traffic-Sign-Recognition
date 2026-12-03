# Traffic Sign Recognition

An end-to-end computer vision project for traffic-sign detection, classification, and video analysis. The workflow is implemented in a Jupyter notebook designed for Google Colab.

## Project overview

The notebook combines two public benchmarks:

- **GTSRB** for 43-class traffic-sign image classification.
- **GTSDB** for traffic-sign object detection.

The project builds a YOLOv8 detector for four grouped sign categories, compares a custom CNN with transfer learning using ResNet18 for 43-class classification, and connects detection with classification for image and video inference. It also explores ByteTrack tracking, temporal voting, and robustness under dark, foggy, blurred, and noisy image conditions.

A web application is a **future-work proposal only**. This repository contains no implemented app.

## Sample results

**End-to-end detection and classification**

![Traffic sign recognition example]

<img width="805" height="482" alt="pipeline_example" src="https://github.com/user-attachments/assets/6cb66f5a-48e4-45ab-974b-d057d2e1e0e0" />

**Watch the tracking demo**

**![video_detect_raw in Media]**

**Examples from held-out images**

![Traffic sign recognition on unseen test images]

<img width="1790" height="766" alt="unseen_test_examples" src="https://github.com/user-attachments/assets/96b22abb-cea2-41e8-9068-f1af3d256dd6" />


**Robustness evaluation**

![End-to-end results under image conditions]

<img width="613" height="374" alt="robustness_chart" src="https://github.com/user-attachments/assets/0ae6e087-0e76-4082-a8d1-135a6500ea91" />

## Notebook results

The notebook's saved outputs report:

- YOLO detection on the held-out detection set: **0.982 mAP@50**, **0.847 mAP@50–95**, **0.981 precision**, and **0.962 recall**.
- Classification comparison: the custom CNN reached **0.980 test accuracy**; ResNet18 reached **0.978 test accuracy** and **0.971 macro F1**. ResNet18 was selected using validation accuracy.
- On the 60-image end-to-end evaluation subset, all 87 matched signs in the normal condition were classified correctly. This is a small evaluation subset and should not be interpreted as a guarantee of real-world performance.

These are the values saved in the notebook outputs; rerunning training may produce different values.

## Run the notebook

1. Open `Traffic_Sign_Recognition.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Set the runtime to use a GPU for practical training time.
3. Run the setup cells. The notebook downloads GTSRB and GTSDB through `kagglehub`; Kaggle access or dataset acceptance may be required.
4. Follow the notebook prompts to mount Google Drive. Training checkpoints and generated outputs are saved under the configured Drive paths.

The notebook was authored for a Colab environment and uses Colab paths. It is not a turnkey local Python package.

## Data and assets

Datasets are downloaded at runtime and are not included in this repository. Please review the dataset pages and their terms before use:

- [GTSRB on Kaggle](https://www.kaggle.com/datasets/meowmeowmeowmeowmeow/gtsrb-german-traffic-sign)
- [GTSDB on Kaggle](https://www.kaggle.com/datasets/safabouguezzi/german-traffic-sign-detection-benchmark-gtsdb)

Model checkpoints, generated videos, and evaluation files are also not included by default; the notebook creates them during execution.

## Main tools

Python, Jupyter/Google Colab, PyTorch, torchvision, Ultralytics YOLOv8, OpenCV, scikit-learn, pandas, NumPy, Matplotlib, and kagglehub.

## Future work

A possible next step is a Streamlit interface for uploading an image or video and viewing detection and classification results. This is a suggested extension; implementation is outside the scope of this project.

