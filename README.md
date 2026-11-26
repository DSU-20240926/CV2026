# CV2026
2026년 2학기 컴퓨터 비전 수업

## Homework

<details>
<summary><b>Homework 1</b></summary>

- ~~[Selfie](./homework/homework1.png)~~
- [Selfie](https://youtu.be/oZzQFv_bN24)
- [Yolo](https://youtu.be/6W6x7mNVsWQ)

</details>

<details>
<summary><b>Homework 2</b></summary>

Keras/TensorFlow를 이용하여 2차원 비선형 데이터(`make_moons`)에 대해 신경망의 용량(Capacity) 변화에 따른 학습 결과(Decision Boundary)를 비교 실험하였습니다. ([Code](./homework/ipynb/HW2.ipynb))

---

#### 1. Case 1: 1 Neuron (Single Layer)
- **Decision Boundary**
  ![Case1 Boundary](./img/2_1.png)
- **결과 분석**: 단일 뉴런 모델은 비선형 달 모양 데이터를 분리할 수 있는 표현력이 부족하여 경계선이 직선 형태로 형성됩니다. 이로 인해 손실값(Loss)이 감소하지 못하고 높게 정체(과소적합)됩니다.

---

#### 2. Case 2: 2-2-1 Structure
- **Decision Boundary**
  ![Case2 Boundary](./img/2_2-2-1.png)
- **결과 분석**: 은닉층(Hidden Layer)이 추가되면서 경계선이 조금씩 꺾이기 시작하며, 단일 뉴런에 비해 손실값이 하락합니다.

---

#### 3. Case 3: 5-5-1 Structure
- **Decision Boundary**
  ![Case3 Boundary](./img/2_5-5-1.png)
- **결과 분석**: 은닉층의 노드 수가 5개로 늘어나면서 결정 경계선이 더욱 유연해지고, 데이터 분리가 안정적으로 이루어집니다.

---

#### 4. Case 4: 10-10-1 Structure
- **Decision Boundary**
  ![Case4 Boundary](./img/2_10-10-1.png)
- **결과 분석**: 신경망 용량이 충분히 커짐에 따라 검은색 결정 경계선이 두 달 모양 데이터를 곡선 형태로 완벽하게 감싸며 분리합니다. Loss 곡선 역시 가장 빠르고 낮게 수렴합니다.

</details>

<details>
<summary><b>Homework 3</b></summary>

Keras/TensorFlow를 이용하여 MNIST 손글씨 데이터셋(28×28, 10개 클래스)에 대해 **FNN(MLP)** 모델과 **CNN** 모델의 구조 및 성능을 비교 실험하였습니다. ([Code](./homework/ipynb/HW3.ipynb))

---

#### 1. 모델 구조 및 최종 테스트 성능 비교

| 모델 | 주요 레이어 구조 | 총 파라미터 수 | Test Accuracy | Test Loss |
| :--- | :--- | :---: | :---: | :---: |
| **FNN (MLP)** | `Flatten` → `Dense(256, sigmoid)` → `Dense(128, sigmoid)` → `Dense(10, softmax)` | 235,146 | **92.57%** | 0.2646 |
| **CNN** | `Conv2D(16, 5×5)` → `MaxPool` → `Conv2D(32, 5×5)` → `MaxPool` → `Flatten` → `Dense(128, relu)` → `Dense(10, softmax)` | **215,370** | **98.94%** | **0.0301** |

---

#### 2. Epoch별 Accuracy & Loss 비교 그래프
![FNN vs CNN Accuracy and Loss](./img/3_fnn_vs_cnn_curve.png)

---

#### 3. 테스트 샘플 예측 결과 비교 (FNN vs CNN)
![FNN vs CNN Sample Predictions](./img/3_fnn_vs_cnn_samples.png)

- **결과 분석**:
  - **CNN**은 FNN보다 파라미터 수가 약 2만 개 더 적음에도 불구하고(215,370개 vs 235,146개), 테스트 정확도는 **+6.37%p 더 높고(98.94% vs 92.57%)**, 테스트 손실(Loss)은 약 **8.8배 더 낮습니다(0.0301 vs 0.2646)**.
  - **구조적 원인**: FNN은 2차원 이미지를 1차원 벡터(784)로 펼치는 과정에서 픽셀 간의 **공간적 위치 정보(Spatial Feature)**가 손실되는 반면, CNN은 `Conv2D`와 `MaxPooling2D`를 통해 이미지의 국소적 형태(선, 곡선, 모서리 등)와 공간 구조를 유지한 채 특징을 추출하므로 이미지 분류에서 훨씬 뛰어난 성능을 보입니다.

</details>
