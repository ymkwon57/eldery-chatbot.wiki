a> # ELSA-situation-recognition
***
ELSA 상황인지 통합 모듈 (식단 + 사람)

## Feature
***
* 웹캠을 통해 음식을 인지 (Yolov2-tiny Object Detector 사용)
* json형식으로 NLP모듈에 전달

## Description
***
[Yolov2-tiny Object Detector]()에 [UEC-FOOD100 Dataset]()


## Setup
***
1. Setup virtualenv OR pipenv. When using pipenv, ensure pip version to be 18.0, not 18.1
2. Install requirements via `pip install -r requirements.txt` or `pipenv sync`

## Configure Module
***
#### 1. `yolo_opencv-webcam.py` file

```python
default_weights = "bin/yolov2-tiny-food100.weights"
default_configs = "cfg/yolov2-tiny-food100.cfg"
default_classes = "FOOD100/food100.names"
default_confidence = 0.1
conf_threshold = 0.1 #threshold를 조정하면 인식의 민감도를 설정할 수 있습니다.
nms_threshold = 0.4
```

#### 2. `cfg/yolov2-food100.cfg` file
```
101| thresh = .05
```

## Execute
***
```bash
$ python main.py
```