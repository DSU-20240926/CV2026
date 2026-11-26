# CV2026
2026년 2학기 컴퓨터 비전 수업

### Homework1

~~[Selfie](./homework/homework1.png)~~
[Selfie](https://youtu.be/oZzQFv_bN24)

[Yolo](https://youtu.be/6W6x7mNVsWQ)


### Homework2
Keras/TensorFlow를 이용하여 2차원 비선형 데이터(`make_moons`)에 대해 신경망의 용량(Capacity) 변화에 따른 학습 결과(Loss 곡선 및 Decision Boundary)를 비교 실험하였습니다.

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
