


# SCAMP Gesture Recognition
### Ultra-Low-Latency On-Sensor Gesture Recognition on the SCAMP5 Pixel Processor Array

Implementation of a hardware-aware convolutional neural network for the **SCAMP5 Pixel Processor Array (PPA)**, based on the paper:

https://arxiv.org/abs/2004.12525


## Pipeline

```
Input Frames
      │
      ▼
Frame Differencing
      │
      ▼
Binary Event Frames
      │
      ▼
Event Heatmap
      │
      ▼
On-Sensor CNN
      │
      ▼
Gesture Prediction
```

---



## Dataset

Event Gesture Dataset:

https://www.kaggle.com/datasets/alby356/eventgestures

