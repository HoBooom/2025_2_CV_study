# 컴퓨터비전 실습

2025년 2학기 인하대학교 컴퓨터비전 수업의 실습과 과제 모음입니다. OpenCV로 고전 영상처리를 직접 구현해 보고, 파라미터를 바꿨을 때 결과가 어떻게 달라지는지 비교했습니다. 후반부에는 scikit-learn과 PyTorch로 이미지 분류를 다룹니다.

## 과제

| 주제 | 내용 | 코드 |
|---|---|---|
| 색상과 히스토그램 | 채널 분리, 반전, 감마 보정, 히스토그램 평활화 | [`homework1`](book/homework1) |
| 필터링과 보간 | 평균 필터 직접 구현, 가우시안·소벨 커널 크기 비교, 보간법 비교 | [`homework2`](book/homework2) |
| 에지와 직선 검출 | 소벨·프리윗·캐니, 허프 변환 임계값 비교, RANSAC | [`homework3`](book/homework3) |
| 특징점 매칭 | SIFT 검출, FLANN 매칭, 호모그래피로 오매칭 제거 | [`homework_week5`](book/homework_week5) |
| 신경망 분류 | PyTorch 학습, 테스트 정확도 92.28% (10 에폭) | [`homework_week9.ipynb`](homework_week9.ipynb) |
| CIFAR-10 분류 | 로지스틱 회귀·나이브 베이즈·KNN 등 고전 모델 비교 | [`CIFAR_10_practice.ipynb`](CIFAR_10_practice.ipynb) |

SIFT 매칭에서 호모그래피를 적용한 결과입니다.

![SIFT 매칭 결과](book/homework_week5/sift_matching_after_Homography.png)

`book/chap2`~`chap6`은 교재 예제를 따라 한 코드입니다.

## 실행

코드가 저장소 루트를 기준으로 이미지를 읽으므로 루트에서 실행합니다.

```bash
pip install opencv-python numpy matplotlib
python book/homework_week5/sift_matching.py
```

노트북은 상단의 Colab 배지로 열 수 있습니다.
